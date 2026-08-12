# AI News Research Automation — n8n Workflow

এই workflow প্রতিদিনের latest AI news automatically fetch করে, AI দিয়ে summarize/classify করে, এবং Google Sheets এ save করে। সাথে top 3 সবচেয়ে LinkedIn-worthy article webhook response এ ফেরত দেয়।

---

## ব্যবহৃত Tech Stack

| Component | Tool |
|---|---|
| Automation platform | n8n |
| News source | GNews API |
| AI summarization/classification | **Groq API** (`llama-3.3-70b-versatile`) — plain HTTP Request node দিয়ে কল করা হয়েছে |
| Storage | Google Sheets |

> **Note:** Assignment এ "Claude (Free)" ব্যবহারের কথা বলা হয়েছিল। Anthropic Claude API-তে স্থায়ী free tier না থাকায় (billing setup ছাড়া request পাঠানো যাচ্ছিল না), একই কাজের জন্য **Groq API** ব্যবহার করা হয়েছে — সম্পূর্ণ ফ্রি, কোনো card ছাড়াই, এবং OpenAI-compatible `chat/completions` endpoint ব্যবহার করে বলে prompt logic প্রায় অপরিবর্তিত রাখা গেছে।

---

## ⚠️ Submit করার আগে অবশ্যই করণীয়

1. **API key regenerate করো** — এই workflow-এর টেস্ট পর্যায়ে GNews ও Groq API key সরাসরি node-এ বসানো হয়েছিল। Submit করার আগে দুটো key-ই নিজ নিজ dashboard থেকে regenerate/revoke করে নতুন key বসাও, যাতে পুরনো key কারো হাতে exposed না থাকে।
2. **Credential-only auth ব্যবহার করো** — Groq node-এর header-এ key hardcode না করে শুধু n8n credential (Header Auth) ব্যবহার করো।

---

## ১. News API (GNews) কনফিগার করা

1. [gnews.io](https://gnews.io) এ ফ্রি account তৈরি করো, dashboard থেকে API key কপি করো
2. **"HTTP Request"** (GNews fetch) node-এ **Query Parameters**:

   | Name | Value |
   |---|---|
   | `q` | `{{ $json.body.topic }}` |
   | `max` | `{{ $json.body.articles }}` |
   | `apikey` | তোমার GNews API key |
   | `lang` | `en` |

3. **URL**: `https://gnews.io/api/v4/search`

GNews free tier-এ দৈনিক request limit থাকে (সাধারণত ১০০/দিন)।

---

## ২. AI (Groq) API কনফিগার করা

1. [console.groq.com](https://console.groq.com) এ ফ্রি account খোলো (card লাগে না), **API Keys** থেকে key generate করো
2. n8n-এ Header Auth credential তৈরি করো:
   - Header Name: `Authorization`
   - Value: `Bearer YOUR_GROQ_API_KEY`
3. **"Groq"** নামের HTTP Request node-এ:

   - **Method**: `POST`
   - **URL**: `https://api.groq.com/openai/v1/chat/completions`
   - **Authentication**: Generic Credential Type → Header Auth (উপরের credential সিলেক্ট করো)
   - **Send Body**: ON, JSON মোডে (expression দিয়ে):
     ```
     {{ JSON.stringify({
       model: "llama-3.3-70b-versatile",
       max_tokens: 500,
       messages: [
         {
           role: "user",
           content: "You are analyzing a news article for a LinkedIn AI content calendar. Return ONLY valid JSON, no markdown fences, no preamble, exactly this shape:\n{\"summary\": \"2-3 sentence summary\", \"key_takeaway\": \"one sentence key takeaway\", \"category\": \"one of: AI Product, AI Research, Funding, Open Source, Business\", \"linkedin_score\": integer 1-10}\n\nArticle Title: " + $json.orig_title + "\nArticle Description: " + $json.description + "\nArticle Content: " + $json.content
         }
       ]
     }) }}
     ```
   - **Settings** ট্যাবে **On Error**: `Continue (using error output)` — একটা article fail করলেও workflow থামবে না
   - **Always Output Data**: ON

4. Response structure (OpenAI-compatible):
   ```json
   { "choices": [ { "message": { "content": "...json string..." } } ] }
   ```
   পরের **"Code in JavaScript"** node-এ এখান থেকে JSON parse করা হয়েছে।

---

## ৩. Google Sheets কনফিগার করা

1. নতুন Google Sheet তৈরি করো, Row 1-এ headers বসাও:
   ```
   Title | Source | Published Date | Summary | Category | LinkedIn Worthiness Score | Article URL
   ```
2. n8n-এ Google Sheets OAuth2 credential দিয়ে account connect করো
3. **"Append row in sheet"** node-এ **Operation**: Append Row, নিজের Document/Sheet সিলেক্ট করো
4. Column mapping (ইতিমধ্যে সেট করা আছে):
   - `Title`, `Source`, `Published Date`, `Article URL` → সরাসরি **"Edit Fields"** node থেকে (`$('Edit Fields').item.json.title` ইত্যাদি) — এতে Groq call-এর পরেও original article data হারায় না
   - `Summary`, `Category`, `LinkedIn Worthiness Score` → **"Code in JavaScript"** node-এর output থেকে (`$json.summary` ইত্যাদি)

> **মাইনর নোট:** `Source` column-এ GNews-এর `source` field একটা object (`{name, url}`) হিসেবে আসে। যদি Sheet-এ শুধু নাম চাও, mapping-এ `$('Edit Fields').item.json.source.name` ব্যবহার করো।

---

## ৪. Workflow Structure

```
Webhook (POST /ai-news)
  → HTTP Request (GNews fetch)
    → Split Out (per article, field: "articles")
      → Edit Fields  [original fields + orig_title/orig_source/orig_url/orig_publishedAt সংরক্ষণ]
        → Groq (HTTP Request → api.groq.com)   [On Error: Continue]
          → Code in JavaScript (parse Groq JSON response)
            → Append row in sheet (Google Sheets)
              → Sort (LinkedIn Worthiness Score, descending)
                → Limit (3)
                  → Respond to Webhook (returns top3 JSON)
```

**কেন "Edit Fields" node দরকার হলো:** HTTP Request node (Groq call) দিয়ে যাওয়ার পর original article fields (title, source, url) হারিয়ে যায় — output-এ শুধু Groq-এর response থাকে। এটা এড়াতে Groq call-এর আগে "Edit Fields" node-এ article-এর দরকারি সব field সংরক্ষণ করা হয়, এবং Google Sheets node-এ `$('Edit Fields').item.json.xxx` দিয়ে সরাসরি ওই node-এর output থেকে data টানা হয় — Groq node-এর মাঝে data হারালেও এতে সমস্যা হয় না।

---

## ৫. Sample Webhook Payload

**Request:**
```
POST https://your-n8n-instance/webhook/ai-news
Content-Type: application/json

{
  "topic": "AI Agents",
  "articles": 5
}
```

**Response:**
```json
{
  "status": "success",
  "processed": 5,
  "top3": [
    {
      "title": "Article title here",
      "source": "Source name",
      "publishedDate": "2026-07-10T03:39:53Z",
      "summary": "2-3 sentence AI-generated summary.",
      "category": "AI Product",
      "linkedin_score": 8,
      "url": "https://..."
    }
  ]
}
```

---

## ৬. কীভাবে Test করবে

```bash
curl -X POST https://your-n8n-instance/webhook/ai-news \
  -H "Content-Type: application/json" \
  -d '{"topic": "AI Agents", "articles": 5}'
```

Test-এর পর Google Sheet-এ নতুন rows চেক করো এবং response-এ `top3` array আসছে কিনা দেখো।

---

## ৭. Known Issues / Limitations

- GNews free tier-এ daily request limit আছে
- Groq free tier-এ rate limit আছে — bulk processing করলে article-এর মাঝে ছোট delay (Wait node) রাখা ভালো
- Groq body-তে expression ব্যবহার না করলে (static text বসে গেলে) সব article-এর জন্য একই বিশ্লেষণ চলে যাবে — body field সবসময় dynamic expression (`$json.orig_title` ইত্যাদি) দিয়ে আছে কিনা নিশ্চিত করে নেওয়া জরুরি
- `Source` column-এ raw object আসতে পারে; প্রয়োজনে `.source.name` ব্যবহার করো
- "Respond to Webhook" node-এ `$input.all()` ব্যবহার করা হয়েছে যাতে Limit node থেকে আসা সব (৩টা) item সহ সম্পূর্ণ `top3` array পাঠানো যায়

---

## ৮. Claude-এ ফিরিয়ে নেওয়া (Optional)

Anthropic billing setup থাকলে **"Groq"** node-এর বদলে:

| Field | Groq (বর্তমান) | Claude |
|---|---|---|
| URL | `https://api.groq.com/openai/v1/chat/completions` | `https://api.anthropic.com/v1/messages` |
| Auth header | `Authorization: Bearer <key>` | `x-api-key: <key>` + `anthropic-version: 2023-06-01` |
| Body `model` | `llama-3.3-70b-versatile` | `claude-sonnet-4-6` |
| Response path (Code node-এ) | `choices[0].message.content` | `content[0].text` |
