# InfoMate

An AI chat app built with Next.js, the Vercel AI SDK, and Mistral AI. Ask it a question and the answer streams in as it's written. Ask about the weather and the model calls a tool, and the app shows live conditions in a card inside the chat.

## How the weather tool works

1. The chat page sends the conversation to `/api/chat`.
2. The route streams a response from Mistral and gives the model a `displayWeather` tool.
3. When a question needs the weather, the model calls the tool with a location.
4. The tool gets current conditions from WeatherAPI.com and returns them as structured data.
5. The chat shows that data as a weather card with temperature, humidity, wind, pressure, and visibility.

Replies are rendered as Markdown, with syntax highlighting for code.

## Run it locally

You need Node.js 20 or later, a [Mistral API key](https://console.mistral.ai/), and a [WeatherAPI.com key](https://www.weatherapi.com/).

```bash
git clone https://github.com/patelsaheb1219/next-ai-sdk-app.git
cd next-ai-sdk-app
npm ci
```

Create a file named `.env.local` in the project folder. Git ignores it, so your keys stay private.

```bash
MISTRAL_API_KEY=your-mistral-key
WEATHER_API_KEY=your-weatherapi-key
```

Start the app:

```bash
npm run dev
```

Open http://localhost:3000/chat and try "What's the weather in Toronto?"

## Where things are

| Path | What it does |
|---|---|
| `src/app/api/chat/route.ts` | Chat endpoint: model, system prompt, and streaming |
| `src/ai/tools.ts` | The weather tool the model can call |
| `src/app/chat/page.tsx` | Chat page |
| `src/components/chat/` | Message list and input box |
| `src/components/weather/weather.tsx` | Weather card |

To add a tool, define it in `src/ai/tools.ts`, then handle its result in `src/components/chat/ChatMessages.tsx`.

## Built with

Next.js 15, React 19, TypeScript, Vercel AI SDK 4, Mistral AI, Zod, and Bootstrap
