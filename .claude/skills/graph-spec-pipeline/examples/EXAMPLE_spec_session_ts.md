# SPEC: session.ts — L0 + L0.5 + L1 + L2

Scrivi questo file seguendo questa specifica. Le firme in L0.5 sono ESATTE — copiale alla lettera. Il flusso in L1 è l'implementazione. Se c'è conflitto tra L0.5 e L1, vince L0.5.

---

## L0 — Grafo Architettura

```
NODO:    session.ts
TIPO:    classe stateful (singleton)
IMPORT:  @anthropic-ai/claude-agent-sdk (query, Options, SDKMessage)
         fs (readFileSync)
         grammy (Context)
         ./config (ALLOWED_PATHS, MCP_SERVERS, QUERY_TIMEOUT_MS, SAFETY_PROMPT,
                   SESSION_FILE, SHARED_SESSION_ID, refreshSharedSessionId,
                   STREAMING_THROTTLE_MS, TEMP_PATHS, THINKING_DEEP_KEYWORDS,
                   THINKING_KEYWORDS, WORKING_DIR)
         ./formatting (formatToolStatus)
         ./handlers/streaming (checkPendingAskUserRequests)
         ./security (checkCommandSafety, isPathAllowed)
         ./types (SavedSession, SessionHistory, StatusCallback, TokenUsage)
EXPORT:  session (istanza singleton di ClaudeSession)
RUOLO:   gestisce lo stato della sessione Claude, invia messaggi all'SDK,
         gestisce streaming, tool safety, persistenza sessioni, stop/resume
```

---

## L0.5 — Interfaccia Pubblica

### Funzioni Helper (scope modulo, non esportate)

```
function getThinkingLevel(message: string): number
function getTextFromMessage(msg: SDKMessage): string | null
```

### Costanti di Modulo

```
const MAX_SESSIONS = 20
```

### Classe: ClaudeSession

#### INIT (valori esatti all'istanziazione):

```
sessionId:         string | null = SHARED_SESSION_ID || null
lastActivity:      Date | null   = null
queryStarted:      Date | null   = null
currentTool:       string | null = null
lastTool:          string | null = null
lastError:         string | null = null
lastErrorTime:     Date | null   = null
lastUsage:         TokenUsage | null = null
lastMessage:       string | null = null
conversationTitle: string | null = null
```

#### STATO PRIVATO (valori esatti):

```
private abortController:              AbortController | null = null
private isQueryRunning:               boolean = false
private stopRequested:                boolean = false
private _isProcessing:                boolean = false
private _wasInterruptedByNewMessage:  boolean = false
```

#### PROPRIETÀ DERIVATE:

```
get isActive(): boolean              → this.sessionId !== null
get isRunning(): boolean             → this.isQueryRunning || this._isProcessing
```

#### METODI PUBBLICI (firme esatte — copiare alla lettera):

```
consumeInterruptFlag(): boolean
markInterrupt(): void
clearStopRequested(): void
startProcessing(): () => void
async stop(): Promise<"stopped" | "pending" | false>
async sendMessageStreaming(
  message: string,
  username: string,
  userId: number,
  statusCallback: StatusCallback,
  chatId?: number,
  ctx?: Context
): Promise<string>
async kill(): Promise<void>
saveSession(): void
getSessionList(): SavedSession[]
resumeSession(sessionId: string): [success: boolean, message: string]
resumeLast(): [success: boolean, message: string]
```

#### METODI PRIVATI:

```
private loadSessionHistory(): SessionHistory
```

### Tipi Referenziati (campi esatti da ./types):

```
SavedSession = {
  session_id: string
  saved_at: string                          ← ISO date string
  working_dir: string
  title: string
}

SessionHistory = {
  sessions: SavedSession[]
}

StatusCallback = (type: string, content: string, segmentId?: number) => Promise<void>

TokenUsage = {
  input_tokens: number
  output_tokens: number
  cache_read_input_tokens?: number
  cache_creation_input_tokens?: number
}
```

### Export:

```
export const session = new ClaudeSession()
```

---

## L1 — Flussi

### HELPER: getThinkingLevel

```
INPUT:  message (string)
LOGIC:
  - lowercase il messaggio
  - cerca in THINKING_DEEP_KEYWORDS (da config) → match = return 50000
  - cerca in THINKING_KEYWORDS (da config) → match = return 10000
  - nessun match → return 0
NOTE: controlla deep PRIMA di normal (deep è più specifico)
```

### HELPER: getTextFromMessage

```
INPUT:  msg (SDKMessage)
LOGIC:
  - se msg.type !== "assistant" → return null
  - cicla msg.message.content, raccoglie tutti i block.type === "text"
  - concatena con join("")
  - se vuoto → return null
  - altrimenti → return stringa concatenata
```

### METODO: consumeInterruptFlag

```
LOGIC:
  - salva _wasInterruptedByNewMessage in variabile locale
  - setta _wasInterruptedByNewMessage = false
  - se era true: setta anche stopRequested = false
  - return il valore salvato
```

### METODO: markInterrupt

```
LOGIC: _wasInterruptedByNewMessage = true
```

### METODO: clearStopRequested

```
LOGIC: stopRequested = false
```

### METODO: startProcessing

```
LOGIC:
  - _isProcessing = true
  - return funzione cleanup: () => { _isProcessing = false }
```

### METODO: stop

```
STEP 1: check_query_running
  SE isQueryRunning AND abortController:
    stopRequested = true
    abortController.abort()
    console.log("Stop requested - aborting current query")
    RETURN "stopped"

STEP 2: check_processing
  SE _isProcessing:
    stopRequested = true
    console.log("Stop requested - will cancel before query starts")
    RETURN "pending"

STEP 3: nothing
  RETURN false
```

### METODO: sendMessageStreaming

```
STEP 1: set_chat_context
  INPUT:  chatId (opzionale)
  LOGIC: se chatId → process.env.TELEGRAM_CHAT_ID = String(chatId)

STEP 2: determine_session_type
  LOGIC: isNewSession = !this.isActive
  OUTPUT: isNewSession: boolean
  LOG:    se resume → "RESUMING session {id}... (thinking={level})"
          se nuovo → "STARTING new Claude session (thinking={level})"
          se nuovo → this.sessionId = null

STEP 3: determine_thinking_level
  CALLS: getThinkingLevel(message) → locale
  OUTPUT: thinkingTokens: 0 | 10000 | 50000
  NOTA:   calcola thinkingLabel per il log: { 0:"off", 10000:"normal", 50000:"deep" }

STEP 4: prepare_message
  INPUT:  message, isNewSession
  LOGIC: se nuova sessione, prepende data/ora formattata:
          "[Current date/time: {weekday, year, month, day, hour, minute, timeZoneName}]\n\n"
          usa toLocaleDateString("en-US", { weekday:"long", year:"numeric",
          month:"long", day:"numeric", hour:"2-digit", minute:"2-digit",
          timeZoneName:"short" })
  OUTPUT: messageToSend

STEP 5: clean_env
  LOGIC: copia process.env, elimina chiave CLAUDECODE
  OUTPUT: cleanEnv
  NOTE:   previene crash "nested session" se bot gira dentro Claude Code

STEP 6: build_options
  LOGIC: costruisce oggetto Options:
    model: "claude-sonnet-4-5"
    cwd: WORKING_DIR
    env: cleanEnv as Record<string, string>
    settingSources: ["user", "project"]
    permissionMode: "bypassPermissions"
    allowDangerouslySkipPermissions: true
    systemPrompt: SAFETY_PROMPT
    mcpServers: MCP_SERVERS
    maxThinkingTokens: thinkingTokens
    additionalDirectories: ALLOWED_PATHS
    resume: this.sessionId || undefined
    SE process.env.CLAUDE_CODE_PATH:
      options.pathToClaudeCodeExecutable = process.env.CLAUDE_CODE_PATH

STEP 7: check_pre_stop
  SE this.stopRequested:
    log "Query cancelled before starting..."
    this.stopRequested = false
    throw new Error("Query cancelled")

STEP 8: init_query_state
  LOGIC:
    this.abortController = new AbortController()
    this.isQueryRunning = true
    this.stopRequested = false
    this.queryStarted = new Date()
    this.currentTool = null
    responseParts: string[] = []
    currentSegmentId = 0
    currentSegmentText = ""
    lastTextUpdate = 0
    queryCompleted = false
    askUserTriggered = false

STEP 9: start_sdk_query
  CALLS: query({ prompt: messageToSend, options: { ...options, abortController: this.abortController } })
          → da @anthropic-ai/claude-agent-sdk
  OUTPUT: queryInstance (async iterable)

STEP 10: event_loop
  LOGIC: ottiene iterator da queryInstance[Symbol.asyncIterator]()
          conta eventi con eventCount

  LOOP while(true):

    10a: TIMEOUT RACE
      Promise.race([iterator.next(), setTimeout reject dopo QUERY_TIMEOUT_MS])
      messaggio timeout: "Inactivity timeout: no events for {sec}s (after {n} events)"
      SE result.done → break

    10b: ABORT CHECK
      SE this.stopRequested → log "Query aborted by user" → break

    10c: CAPTURE SESSION ID
      SE !this.sessionId AND event.session_id:
        this.sessionId = event.session_id
        log "GOT session_id: {first8chars}..."
        this.saveSession()

    10d: HANDLE ASSISTANT MESSAGE (event.type === "assistant")
      Per ogni block in event.message.content:

        10d-i: THINKING (block.type === "thinking")
          log "THINKING BLOCK: {first100chars}..."
          CALLS: statusCallback("thinking", block.thinking)

        10d-ii: TOOL USE (block.type === "tool_use")
          toolName = block.name
          toolInput = block.input as Record<string, unknown>

          SAFETY BASH:
            SE toolName === "Bash":
              command = String(toolInput.command || "")
              CALLS: checkCommandSafety(command) → da ./security
              SE !isSafe: log "BLOCKED: {reason}"
                CALLS: statusCallback("tool", "BLOCKED: {reason}")
                throw new Error("Unsafe command blocked: {reason}")

          SAFETY FILE:
            SE toolName in ["Read","Write","Edit"]:
              filePath = String(toolInput.file_path || "")
              SE filePath:
                isTmpRead = toolName === "Read" AND
                  (TEMP_PATHS.some(p => filePath.startsWith(p)) OR filePath.includes("/.claude/"))
                SE !isTmpRead AND !isPathAllowed(filePath):
                  log "BLOCKED: File access outside allowed paths: {filePath}"
                  CALLS: statusCallback("tool", "Access denied: {filePath}")
                  throw new Error("File access blocked: {filePath}")

          SEGMENT END:
            SE currentSegmentText non vuoto:
              CALLS: statusCallback("segment_end", currentSegmentText, currentSegmentId)
              currentSegmentId++
              currentSegmentText = ""

          DISPLAY TOOL:
            CALLS: formatToolStatus(toolName, toolInput) → da ./formatting
            this.currentTool = toolDisplay
            this.lastTool = toolDisplay
            log "Tool: {toolDisplay}"
            SE !toolName.startsWith("mcp__ask-user"):
              CALLS: statusCallback("tool", toolDisplay)

          ASK USER:
            SE toolName.startsWith("mcp__ask-user") AND ctx AND chatId:
              await delay 200ms
              loop 3 tentativi:
                CALLS: checkPendingAskUserRequests(ctx, chatId) → da ./handlers/streaming
                SE trovato: askUserTriggered = true → break
                SE non ultimo tentativo: await delay 100ms

        10d-iii: TEXT (block.type === "text")
          responseParts.push(block.text)
          currentSegmentText += block.text
          THROTTLE: se Date.now() - lastTextUpdate > STREAMING_THROTTLE_MS
                    AND currentSegmentText.length > 20:
            CALLS: statusCallback("text", currentSegmentText, currentSegmentId)
            lastTextUpdate = Date.now()

    10e: ASK USER BREAK
      SE askUserTriggered → break

    10f: RESULT (event.type === "result")
      log "Response complete"
      queryCompleted = true
      SE event.usage:
        this.lastUsage = event.usage as TokenUsage
        log "Usage: in={input} out={output} cache_read={cr} cache_create={cc}"

STEP 11: error_handling (catch)
  LOGIC:
    errorStr = String(error).toLowerCase()
    classifica:
      isCleanupError: "cancel" OR "abort"
      isTimeoutError: "inactivity timeout"
      isCrashError: "exited with code"
      isNetworkError: "econnrefused" OR "etimedout" OR "fetch failed"

    SEMPRE: this.lastError = String(error).slice(0, 200)
            this.lastErrorTime = new Date()

    SE isTimeoutError:
      log "TIMEOUT: {error}"
      SE this.abortController: abort()
      throw new Error("Query timed out (no response from Claude). Try again.")

    SE isCrashError:
      log "CRASH: {error}"
      throw error

    SE isNetworkError:
      log "NETWORK ERROR: {error}"
      throw error

    SE isCleanupError AND (queryCompleted OR askUserTriggered OR this.stopRequested):
      log warn "Suppressed post-completion error: {error}"
      (NON throw — soppresso)

    ALTRIMENTI:
      log "Error in query: {error}"
      throw error

STEP 12: cleanup (finally)
  SEMPRE:
    this.isQueryRunning = false
    this.abortController = null
    this.queryStarted = null
    this.currentTool = null

STEP 13: post_query (dopo try/catch/finally, solo se nessun throw)
  this.lastActivity = new Date()
  this.lastError = null
  this.lastErrorTime = null
  this.saveSession()

  SE askUserTriggered:
    CALLS: statusCallback("done", "")
    RETURN "[Waiting for user selection]"

  SE currentSegmentText non vuoto:
    CALLS: statusCallback("segment_end", currentSegmentText, currentSegmentId)

  CALLS: statusCallback("done", "")
  RETURN responseParts.join("") || "No response from Claude."
```

### METODO: kill

```
STEP 1: SE this.sessionId → this.saveSession()
STEP 2: this.sessionId = null
        this.lastActivity = null
        this.conversationTitle = null
        log "Session cleared"
```

### METODO: saveSession

```
STEP 1: guard — se !this.sessionId → return
STEP 2: CALLS this.loadSessionHistory()
STEP 3: crea SavedSession:
          session_id: this.sessionId
          saved_at: new Date().toISOString()
          working_dir: WORKING_DIR
          title: this.conversationTitle || "Sessione senza titolo"
STEP 4: cerca esistente con stesso session_id
        SE trovato → sostituisci in posto
        SE non trovato → unshift (aggiungi in testa)
STEP 5: history.sessions = history.sessions.slice(0, MAX_SESSIONS)
STEP 6: Bun.write(SESSION_FILE, JSON.stringify(history, null, 2))
        log "Session saved to {SESSION_FILE}"
FAIL:   catch → console.warn("Failed to save session: {error}")
```

### METODO: loadSessionHistory (privato)

```
STEP 1: Bun.file(SESSION_FILE)
        SE file.size falsy → return { sessions: [] }
STEP 2: readFileSync(SESSION_FILE, "utf-8")
STEP 3: JSON.parse → return as SessionHistory
FAIL:   catch → return { sessions: [] }
```

### METODO: getSessionList

```
CALLS: this.loadSessionHistory()
RETURN: history.sessions (tutte, senza filtro)
```

### METODO: resumeSession

```
STEP 1: CALLS this.loadSessionHistory()
STEP 2: cerca session con session_id === parametro
        SE non trovata → return [false, "Sessione non trovata"]
STEP 3: this.sessionId = trovata.session_id
        this.conversationTitle = trovata.title
        this.lastActivity = new Date()
        log "Resumed session {id}... - \"{title}\""
RETURN: [true, "Ripresa sessione: \"{title}\""]
```

### METODO: resumeLast

```
STEP 1: CALLS this.getSessionList()
        SE vuota → return [false, "Nessuna sessione salvata"]
STEP 2: CALLS this.resumeSession(sessions[0].session_id)
        RETURN risultato
```

---

## L2 — Contratti Funzioni Esterne

### query (SDK)
```
SIGNATURE:     ({ prompt: string, options: Options & { abortController } }) → AsyncIterable
FILE:      @anthropic-ai/claude-agent-sdk
OUTPUT:    eventi: { type: "assistant", session_id?, message: { content: Block[] } }
                   { type: "result", usage?: TokenUsage }
           Block = { type: "text", text } | { type: "thinking", thinking }
                 | { type: "tool_use", name, input }
EFFECTS:   crea/riprende sessione Claude, esegue tool sul filesystem
```

### checkCommandSafety
```
SIGNATURE:     (command: string) → [isSafe: boolean, reason: string]
FILE:      ./security
PURE:      sì
```

### isPathAllowed
```
SIGNATURE:     (filePath: string) → boolean
FILE:      ./security
PURE:      sì
```

### formatToolStatus
```
SIGNATURE:     (toolName: string, toolInput: Record<string, unknown>) → string
FILE:      ./formatting
PURE:      sì
```

### checkPendingAskUserRequests
```
SIGNATURE:     (ctx: Context, chatId: number) → Promise<boolean>
FILE:      ./handlers/streaming
EFFECTS:   legge file, manda messaggio Telegram
```

---
