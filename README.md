![Punya Jain — Backend and AI systems. A Delhi Metro train passes India Gate at sunset.](./delhi.svg)

[Portfolio](https://punk.is-a.dev/) · [LinkedIn](https://www.linkedin.com/in/punya-jain-40ab8b2a6/) · [Email me](mailto:punya01155@gmail.com)

**Hey, I’m Punya.** I build backends and AI tools in Delhi, mostly in **TypeScript** and **Python**. I graduate in 2027 and I’m open to backend and AI engineering roles.

My favorite bugs come back with `200 OK`. At **Fujitsu**, that meant catching AI-generated tests that looked right but didn’t run. I built a FastAPI pipeline with **22 checks** that cut manual test writing time by **85%**.

## Pick a stop

`01` **[Beacon](https://github.com/punyajain1/Beacon)** · *Does this headline matter to my portfolio?*  
Beacon combines your holdings, fresh news and market signals to explain a buy, hold or sell call.

`02` **[IntelliGuide](https://github.com/punyajain1/Intelliguide)** · *What should I practice next?*  
It spots weak topics in your Codeforces submissions. **600+ people** used it in the first **48 hours**.

`03` **[ApplyFlow](https://github.com/punyajain1/ApplyFlow)** · *Why check eight job boards before breakfast?*  
My pipeline finds jobs across boards and company sites, then ranks them against your résumé.

`04` **[BackdoorCity](https://github.com/punyajain1/BackdoorCity)** · *Can you gift a day out and keep it a surprise?*  
Turn local recommendations into a mystery itinerary that unfolds one clue at a time.

`05` **[Detour](https://github.com/punyajain1/Detour)** · *What if doomscrolling taught me something?*  
Now I can scroll from a NASA photo to an open-source project to a coding challenge.

<details>
<summary><strong>Behind the scenes · Why Beacon scores news on demand</strong></summary>

Beacon streams articles from a dozen sources. Running FinBERT on every headline would eat through the free quota, even for articles nobody reads.

So I split the work. News arrives over a WebSocket. Sentiment analysis runs only when someone asks for it, either for one article or for the latest ten.

**Built with** TypeScript, Express, PostgreSQL, Prisma and FinBERT.

</details>

<details>
<summary><strong>Mystery stop</strong> · I’m a gate you can’t close. You passed me at sunset. Where am I?</summary>

**India Gate**, right under the sun in the banner. That’s the idea behind a mystery day out in BackdoorCity.

</details>
