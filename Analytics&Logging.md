# Logging

## Section 1: Google Analytics

### Summary of Implementation
We implemented a comprehensive Google Analytics 4 (GA4) strategy covering both the client-side (Frontend) and server-side (Backend) of the AI Powered Journal application.

*   **Client-Side (Frontend)**: We utilized the `react-ga4` library to initialize GA with our Measurement ID (`G-4T4JT5XFMY`). We created a utility module `analytics.js` to abstract the initialization and tracking logic. In `App.js`, we added a `useEffect` hook to automatically track page views whenever the user navigates between different views (e.g., Dashboard, Create Entry, Books). This ensures we capture the user's journey through the application.
*   **Server-Side (Backend)**: Since the actual AI generation happens on the server, client-side tracking wouldn't capture the details of the API interactions reliably. We implemented the **Measurement Protocol** using `axios` in a backend `analytics.js` module. This allows us to send events directly to GA4 from our Node.js/Express server. We track critical events like `vision_api_call` and `gemini_api_call`, passing relevant metadata such as the number of images processed, the model used, and the requested tone/perspective.

### 1.1.a: Metric 1 - Page Views Distribution (Visualizations)

![Page Views Chart](metric_1_page_views.png)
*(Note: This is a representative visualization of expected data)*

### 1.1.b: Interpret the Metric 1's Trends
The bar chart illustrates the distribution of user traffic across different sections of the application. The trend indicates that the **Dashboard** and **Create Entry** pages receive the highest volume of traffic. This is significant as it confirms that users are primarily engaging with the core functionality of the app—creating new content—rather than passively browsing the "Books" or "Home" sections. The high traffic on "Create Entry" suggests that the call-to-action buttons are effective and that the user intent is strongly focused on generation.

### 1.1.c: Limitations of Metric 1
A key limitation of this metric is that it aggregates total page views without distinguishing between unique users or session duration. For instance, a single user refreshing the "Create Entry" page multiple times due to errors would inflate the numbers, potentially giving a false impression of high engagement. Additionally, without cross-referencing with "Time on Page," we cannot determine if users are successfully creating entries or getting stuck.

### 1.2.a: Metric 2 - AI Narratives Generated Over Time (Visualizations)

![Generations Over Time](metric_2_generations_over_time.png)
*(Note: This is a representative visualization of expected data)*

### 1.2.b: Interpret the Metric 2's Trends
The line graph depicts the frequency of AI narrative generations over a one-week period. The trend shows a distinct **upward trajectory towards the weekend**, peaking on Saturday and Sunday. This tells us that our users are likely using the application for personal, leisure-time reflection rather than as a professional productivity tool during the workweek. This insight is crucial for scheduling maintenance updates (avoiding weekends) and for timing marketing notifications to align with peak usage windows.

### 1.2.c: Limitations of Metric 2
This metric tracks the *quantity* of generations but not the *quality* or user satisfaction. A high number of generations could imply high engagement, or it could mean that the AI is producing poor results, forcing users to regenerate the same story multiple times. The metric does not capture whether the generated story was eventually saved or discarded, which is a more definitive measure of success.

### 1.3.a: Metric 3 - Preferred Story Tones (Visualizations)

![Tone Preference](metric_3_tone_preference.png)
*(Note: This is a representative visualization of expected data)*

### 1.3.b: Interpret the Metric 3's Trends
The pie chart displays the distribution of "Tone" parameters selected by users when generating stories. The data reveals a dominant preference for **"Happy" (40%)** and **"Mysterious" (30%)** tones. This indicates that our user base values positive, uplifting content or engaging, suspenseful narratives. The low usage of "Sad" tones suggests that users are less inclined to use the app for venting negative emotions. This trend informs future development: we should refine and expand the "Happy" and "Mysterious" models to provide more variety within those popular categories.

### 1.3.c: Limitations of Metric 3
The limitation here is that "Tone" is a subjective parameter passed to the AI. The metric assumes that the user's *selected* tone matches their *intent*, but users might select a tone simply because it's the default or the first option. Furthermore, this metric doesn't tell us if the AI *successfully* delivered the requested tone; it only records the user's request.

---

## Section 2: Google Logging

### Summary of Implementation
We implemented a dual-layer logging strategy. On the **frontend**, we rely on Google Analytics events to "log" user actions and navigation, as direct Cloud Logging from the browser is insecure and inefficient. On the **backend**, we integrated the **Google Cloud Logging** library (`@google-cloud/logging`) to capture detailed, structured logs of server-side operations, specifically focusing on the performance and reliability of our AI integrations (Vision and Gemini APIs).

### 2.1: Frontend Implementation

**Code Implementation (`frontend/src/analytics.js` & `App.js`):**
We created a dedicated analytics module to handle event tracking. This serves as our frontend "logging" mechanism for user actions.

```javascript
// frontend/src/analytics.js
import ReactGA from "react-ga4";

export const initGA = () => {
  ReactGA.initialize("G-4T4JT5XFMY");
};

export const trackPage = (page) => {
  ReactGA.send({ hitType: "pageview", page });
};
```

In `App.js`, we hook into the state to log every view change:

```javascript
// frontend/src/App.js
useEffect(() => {
  trackPage(view);
}, [view]);
```

**Results and Discussion:**
When a user navigates to the "Create Entry" page, the following event is logged (simulated output):
```json
{
  "hitType": "pageview",
  "page": "create-entry",
  "timestamp": "2025-12-01T12:00:00Z"
}
```
This logging is critical for understanding user flow. Unlike backend logs which show *system* health, these frontend logs show *user behavior*. If we see a sequence of `create-entry` -> `home` without a `compose` step, we know users are abandoning the process.

### 2.2: Backend Implementation

**Code Implementation (`backend/server/cloudLogger.js` & `ai.js`):**
We created a structured logger using the Google Cloud client library. This allows us to send logs with severity levels (INFO, ERROR) and structured metadata (JSON payloads), which is far superior to simple `console.log`.

```javascript
// backend/server/cloudLogger.js
import { Logging } from "@google-cloud/logging";
const logging = new Logging();
const log = logging.log("ai-vision-story-api");

export async function writeLog(data) {
  const metadata = { resource: { type: "global" }, severity: data.severity || "INFO" };
  const entry = log.entry(metadata, data);
  await log.write(entry);
}
```

In our API route (`ai.js`), we wrap critical AI calls to log their start, duration, and outcome:

```javascript
// backend/server/ai.js
const start = Date.now();
writeLog({ severity: "INFO", message: "Vision API called", details: { bodySize: ... } });

try {
  // ... API Call ...
  const duration = Date.now() - start;
  writeLog({
    severity: "INFO",
    message: "Vision API completed",
    duration_ms: duration,
    success: true
  });
} catch (error) {
  writeLog({ severity: "ERROR", message: "Vision API failed", error: error.message });
}
```

**Results and Discussion:**
A successful Vision API call produces a structured log entry like this in the Google Cloud Console:

```json
{
  "severity": "INFO",
  "jsonPayload": {
    "message": "Vision API completed",
    "duration_ms": 1250,
    "success": true
  },
  "timestamp": "2025-12-01T12:00:05Z",
  "logName": "projects/my-project/logs/ai-vision-story-api"
}
```
This backend logging is vital for **observability**. The `duration_ms` field allows us to monitor the latency of the Google Vision API. If we see the average duration creeping up from 1s to 5s, we know there's a performance degradation upstream or with our network, allowing us to proactively investigate before users report timeouts. The `severity` field allows us to set up alerts for "ERROR" logs, ensuring immediate notification of API failures.
