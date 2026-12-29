import { Redis } from "@upstash/redis";

const redis = Redis.fromEnv();

// One Redis key stores only the latest Roblox message.
const LATEST_MESSAGE_KEY = "roblox:chat:latest";
const MAX_MESSAGE_LENGTH = 500;
const MAX_JOB_ID_LENGTH = 128;

function response(data, status = 200) {
  return new Response(JSON.stringify(data), {
    status,
    headers: {
      "Content-Type": "application/json; charset=utf-8",
      "Cache-Control": "no-store",
      "Access-Control-Allow-Origin": "*",
      "Access-Control-Allow-Methods": "GET, POST, OPTIONS",
      "Access-Control-Allow-Headers": "Content-Type",
    },
  });
}

export async function OPTIONS() {
  return response(null, 204);
}

// Returns the single most recently submitted message.
export async function GET() {
  try {
    const latest = await redis.get(LATEST_MESSAGE_KEY);

    return response({
      success: true,
      data: latest ?? null,
    });
  } catch (error) {
    console.error("Redis GET failed:", error);
    return response({
      success: false,
      error: "Unable to retrieve the latest message",
    }, 500);
  }
}

// Replaces the previous message. No message history is maintained.
export async function POST(request) {
  try {
    let body;

    try {
      body = await request.json();
    } catch {
      return response({ success: false, error: "Invalid JSON body" }, 400);
    }

    // Accept both { message, jobId } and { data: { message, jobId } }.
    const input = body?.data ?? body;

    if (!input || typeof input !== "object" || Array.isArray(input)) {
      return response({ success: false, error: "Request body must be a JSON object" }, 400);
    }

    if (typeof input.message !== "string" || typeof input.jobId !== "string") {
      return response({
        success: false,
        error: "Both message and jobId must be strings",
      }, 400);
    }

    const message = input.message.trim();
    const jobId = input.jobId.trim();

    if (!message) {
      return response({ success: false, error: "Message cannot be empty" }, 400);
    }

    if (message.length > MAX_MESSAGE_LENGTH) {
      return response({
        success: false,
        error: `Message must not exceed ${MAX_MESSAGE_LENGTH} characters`,
      }, 400);
    }

    if (!jobId) {
      return response({ success: false, error: "jobId cannot be empty" }, 400);
    }

    if (jobId.length > MAX_JOB_ID_LENGTH) {
      return response({
        success: false,
        error: `jobId must not exceed ${MAX_JOB_ID_LENGTH} characters`,
      }, 400);
    }

    const latestMessage = { message, jobId };

    // SET replaces the value at this key; it does not append a list entry.
    await redis.set(LATEST_MESSAGE_KEY, latestMessage);

    return response({
      success: true,
      data: latestMessage,
    });
  } catch (error) {
    console.error("Redis POST failed:", error);
    return response({
      success: false,
      error: "Unable to save the latest message",
    }, 500);
  }
}
