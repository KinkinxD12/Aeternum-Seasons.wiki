# Performance and best practices

Start with `particles.mode` set to `LOW` in `config.yml`. Try `OFF` to isolate particle load or `HIGH` for full effects.

Custom farms default to 32 visual models per chunk and 512 globally. Above the limit, base blocks can remain visible while some hanging fruit is hidden. Spread plantings across chunks before raising the limits.

Compare the same farm with and without nearby players. Record server tick time and client FPS separately. Bedrock viewers can trigger full biome refreshes. Check `/season farming stats` and the console before increasing view distance.

[View this page for the previous plugin line](https://github.com/KinkinxD12/Aeternum-Seasons/wiki/Performance-%26-Best-Practices/12d5359154b813a7735f5b5cba80639fe693ae10)
