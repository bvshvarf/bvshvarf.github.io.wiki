# Frontend Logging — DataSeq  
# **Author(s):** Logan

# Backend Logging — DataSeq  
**Owner:** Logan

This document outlines the backend logging system in DataSeq, focusing on its differences from frontend logging and its importance in tracking system and job-level operations.

---

## Shared Features with Frontend Logging

Backend logging shares the following characteristics with the frontend logger:

- **Log Format:**  
  `[YYYY-MM-DD HH:MM:SS] ACTION_TYPE: Description of action (Metadata)`

- **Output Modes:**  
  - Console  
  - File (`log.txt`)  
  - Both (configured via `.env` using `LOG_MODE`)

- **Configuration:**  
  Logging behavior is defined in `.env` (e.g., `LOG_MODE=both`, `LOG_FILE_PATH=logs/log.txt`)

- **Future Plans:**  
  Logging mode may be made configurable at runtime through an administrative settings panel

---

## Key Features (Backend-Specific)

### Logged Action Types

Backend logs capture system-critical events, job execution states, and integration with external services:

- **Job Execution**
  - `JOB_START`: A backend job has been launched
  - `JOB_COMPLETE`: The job completed successfully
  - `JOB_FAIL`: The job terminated with an error

- **System Errors**
  - `ERROR`: Unhandled exceptions, file issues, or configuration errors

- **Backend Operations**
  - `PREPROCESS`, `VALIDATE`, `CONFIG_PARSE`: Backend-specific processing stages

- **External Communication**
  - `HPC_SUBMIT`, `API_CALL`: Interactions with external systems such as HPC clusters or APIs

---

### Archiving and Rotation

Unlike the frontend, backend logs are written to persistent files and support automated rotation:

- **Rotation Triggers:**
  - File size exceeds a defined limit (e.g., 5MB)
  - Time-based rotation (e.g., daily)

- **Rotated File Format:**

- **Common Rotation Tools:**
- `logrotate` (Linux-based systems)
- `winston-daily-rotate-file` (Node.js)
- `RotatingFileHandler` (Python)

---

## Implementation Notes

Backend logging is implemented using structured and scalable logging libraries depending on the stack:

- **Node.js:** `winston`, `pino`  
- **Python:** `logging`, `loguru`  
- **Java:** `Log4j`, `java.util.logging`

**work in progress code: (Node.js with Winston):**

```js
const winston = require('winston');
const logger = winston.createLogger({
format: winston.format.combine(
  winston.format.timestamp(),
  winston.format.printf(({ timestamp, level, message }) =>
    `[${timestamp}] ${level.toUpperCase()}: ${message}`)
),
transports: [
  new winston.transports.Console(),
  new winston.transports.File({ filename: 'logs/log.txt' })
]
});

logger.info('JOB_START: Processing sample.fastq');


This document outlines the frontend logging system in DataSeq, which captures user interactions and UI-driven events for traceability, debugging, and auditing.

---

## Shared Features with Backend Logging

Frontend logging shares the following characteristics with the backend logger:

- **Log Format:**  
  `[YYYY-MM-DD HH:MM:SS] ACTION_TYPE: Description of action (Metadata)`

- **Output Modes:**  
  - Console  
  - File (`log.txt`)  
  - Both (controlled via `.env` using `VITE_LOG_MODE`)

- **Configuration:**  
  Logging behavior is defined in `.env` (e.g., `VITE_LOG_MODE=both`)

- **Future Plans:**  
  A runtime-configurable UI setting is planned for future enhancement

---

## Key Features (Frontend-Specific)

### Logged Action Types

Frontend logs are focused on user behavior and interface-level activity:

- **User Interactions**
  - `CLICK`, `NAVIGATE`, `SUBMIT`: Button presses, navigation changes, form submissions

- **System Messages**
  - `ERROR`, `WARNING`, `NOTIFY`: Feedback presented to the user

- **Data Operations**
  - `IMPORT`, `EXPORT`, `QUERY`: Initiated from the UI

---

### Output and Access

Logs can be directed to the developer console, stored in memory for file-based export, or both:

- **Console Output**  
  Logs appear in the browser’s developer console for immediate feedback

- **File Output**  
  Logs are buffered in memory and can be downloaded on demand as `log.txt`

- **Log Management Functions:**
  - `downloadLog()`: Downloads the current log buffer
  - `clearLog()`: Clears the buffer (e.g., after saving)

Logging is implemented in `src/utils/clientLogger.js` using environment-based control.

---

### Implementation Notes

Logging is implemented in JavaScript and uses a flexible utility architecture. Behavior is governed by the `VITE_LOG_MODE` environment variable.

**Example (`clientLogger.js`):**

```js
function log(actionType, message) {
  const formatted = `[${new Date().toISOString().replace('T', ' ').substring(0, 19)}] ${actionType.toUpperCase()}: ${message}`;

  if (LOG_MODE === 'console' || LOG_MODE === 'both') {
    console.log(formatted);
  }

  if (LOG_MODE === 'file' || LOG_MODE === 'both') {
    logBuffer += formatted + '\n';
  }
}
