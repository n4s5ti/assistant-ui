## aui-perf nightly record

_3 points · 2026-12-16T00:31:17.874Z to 2026-12-17T11:06:08.892Z · latest runner: Intel(R) Xeon(R) 6975P-C · Node v26.13.0_

| bench | latest | Δ7d | Δ30d | min | max | points |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 chunks from one source stream | 557.63µs |  |  | 551.93µs | 887.56µs | 3 |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 controller.enqueue calls | 809.47µs |  |  | 793.85µs | 1.302ms | 3 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 16 deltas × 250 chars | 34.21µs |  |  | 33.00µs | 54.49µs | 3 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 250 deltas × 16 chars | 365.27µs |  |  | 359.48µs | 644.86µs | 3 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 4000 deltas × 1 char (per-token) | 5.634ms |  |  | 5.615ms | 9.994ms | 3 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 100 deltas | 154.77µs |  |  | 153.91µs | 273.91µs | 3 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 1000 deltas | 1.412ms |  |  | 1.382ms | 2.526ms | 3 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 4000 deltas | 5.637ms |  |  | 5.632ms | 9.949ms | 3 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 100 deltas | 6.38µs |  |  | 6.32µs | 10.48µs | 3 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 1000 deltas | 53.51µs |  |  | 52.97µs | 89.18µs | 3 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 4000 deltas | 211.13µs |  |  | 209.35µs | 346.26µs | 3 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 128 parts, distinct providers (stress) | 56.51µs |  |  | 55.10µs | 103.30µs | 3 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 16 parts, one repeated provider | 31.43µs |  |  | 31.28µs | 61.04µs | 3 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 2 parts, one repeated provider | 31.80µs |  |  | 31.65µs | 58.40µs | 3 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 512 parts, distinct providers (stress) | 197.57µs |  |  | 193.61µs | 308.64µs | 3 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 10 static tools | 45.61µs |  |  | 45.39µs | 70.91µs | 3 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 100 static tools | 474.88µs |  |  | 465.89µs | 653.01µs | 3 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 10 static tools | 6.22µs |  |  | 6.17µs | 9.53µs | 3 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 100 static tools | 54.26µs |  |  | 51.04µs | 76.08µs | 3 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 100 deltas | 437.56µs |  |  | 437.56µs | 765.22µs | 3 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 1000 deltas | 3.662ms |  |  | 3.662ms | 6.416ms | 3 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 4000 deltas | 14.290ms |  |  | 14.252ms | 25.369ms | 3 |
| data-stream › assistant-stream: data stream decode + accumulate, one tool-call start per part › 100 parts | 2.601ms |  |  | 2.482ms | 3.752ms | 3 |
| data-stream › assistant-stream: data stream decode + accumulate, one tool-call start per part › 2000 parts | 61.686ms |  |  | 61.238ms | 106.297ms | 3 |
| data-stream › assistant-stream: data stream decode + accumulate, one tool-call start per part › 500 parts | 12.815ms |  |  | 12.241ms | 17.637ms | 3 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 100 deltas | 208.60µs |  |  | 205.38µs | 365.44µs | 3 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 1000 deltas | 2.042ms |  |  | 2.025ms | 3.541ms | 3 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 4000 deltas | 8.246ms |  |  | 8.226ms | 13.994ms | 3 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 1000 messages, 6-part replies | 212.86µs |  |  | 201.44µs | 286.99µs | 3 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 5000 messages, 20-part replies | 1.310ms |  |  | 1.310ms | 2.009ms | 3 |
| external-message-conversion › core: external message reasoning continuations › 100 matches | 41.94µs |  |  | 41.94µs | 64.72µs | 3 |
| external-message-conversion › core: external message reasoning continuations › 1000 matches | 419.61µs |  |  | 418.47µs | 644.41µs | 3 |
| external-message-conversion › core: external message reasoning continuations › 5000 matches | 2.283ms |  |  | 2.273ms | 3.439ms | 3 |
| external-message-conversion › core: external message tool results › 100 matches | 52.84µs |  |  | 52.84µs | 76.13µs | 3 |
| external-message-conversion › core: external message tool results › 1000 matches | 526.65µs |  |  | 526.65µs | 759.22µs | 3 |
| external-message-conversion › core: external message tool results › 5000 matches | 2.806ms |  |  | 2.801ms | 4.009ms | 3 |
| external-message-conversion › core: external message unique tool calls › 100 matches | 27.14µs |  |  | 27.14µs | 39.84µs | 3 |
| external-message-conversion › core: external message unique tool calls › 1000 matches | 255.44µs |  |  | 255.44µs | 382.51µs | 3 |
| external-message-conversion › core: external message unique tool calls › 5000 matches | 1.382ms |  |  | 1.382ms | 2.068ms | 3 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 1 text parts | 0.17µs |  |  | 0.17µs | 0.28µs | 3 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 10 text parts | 0.30µs |  |  | 0.30µs | 0.46µs | 3 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 100 text parts | 1.58µs |  |  | 1.57µs | 2.68µs | 3 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 1 tool calls | 0.38µs |  |  | 0.38µs | 0.63µs | 3 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 10 tool calls | 2.27µs |  |  | 2.27µs | 3.23µs | 3 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 100 tool calls | 20.00µs |  |  | 19.69µs | 29.36µs | 3 |
| interactable-array-patches › core: id-keyed interactable array patches › 1000 items and patches | 113.06µs |  |  | 111.52µs | 142.01µs | 3 |
| interactable-array-patches › core: id-keyed interactable array patches › 5000 items and patches | 632.31µs |  |  | 620.20µs | 801.88µs | 3 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tilde runs on one line | 1.958ms |  |  | 1.958ms | 2.730ms | 3 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tildes after prose | 118.75µs |  |  | 118.75µs | 207.42µs | 3 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 triple-backtick spans on one line | 2.581ms |  |  | 2.546ms | 3.543ms | 3 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 5,000 code spans in one paragraph | 348.29µs |  |  | 343.18µs | 506.67µs | 3 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, mixed message, 100 sections | 490.03µs |  |  | 490.03µs | 652.38µs | 3 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tilde runs on one line | 5.823ms |  |  | 5.804ms | 7.881ms | 3 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tildes after prose | 483.02µs |  |  | 483.02µs | 982.77µs | 3 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 triple-backtick spans on one line | 14.883ms |  |  | 14.387ms | 20.684ms | 3 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 5,000 code spans in one paragraph | 2.324ms |  |  | 2.319ms | 3.506ms | 3 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, mixed message, 100 sections | 1.784ms |  |  | 1.784ms | 2.468ms | 3 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown | 2.013ms |  |  | 2.004ms | 3.027ms | 3 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown deferred | 2.223ms |  |  | 2.223ms | 3.307ms | 3 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown | 13.475ms |  |  | 13.372ms | 21.735ms | 3 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown deferred | 14.707ms |  |  | 14.707ms | 22.915ms | 3 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 1 paragraphs | 1.158ms |  |  | 1.104ms | 1.378ms | 3 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 10 paragraphs | 1.962ms |  |  | 1.878ms | 2.966ms | 3 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 50 paragraphs | 6.618ms |  |  | 6.434ms | 9.703ms | 3 |
| markdown-streaming › react-markdown: the same token with defer on › 1 paragraphs deferred | 1.327ms |  |  | 1.198ms | 1.450ms | 3 |
| markdown-streaming › react-markdown: the same token with defer on › 10 paragraphs deferred | 1.459ms |  |  | 1.356ms | 1.923ms | 3 |
| markdown-streaming › react-markdown: the same token with defer on › 50 paragraphs deferred | 3.731ms |  |  | 3.731ms | 4.777ms | 3 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 1000 character argument in 16-character deltas | 197.11µs |  |  | 195.71µs | 331.15µs | 3 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 10000 character argument in 16-character deltas | 1.642ms |  |  | 1.589ms | 2.800ms | 3 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 500 short object entries in 16-character deltas | 184.778ms |  |  | 182.422ms | 278.709ms | 3 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 50000 character argument in 16-character deltas | 8.243ms |  |  | 7.795ms | 13.122ms | 3 |
| react-pi-message-projection › react-pi: streaming tail projection › 10 stable messages | 1.22µs |  |  | 1.17µs | 2.36µs | 3 |
| react-pi-message-projection › react-pi: streaming tail projection › 1000 stable messages | 5.53µs |  |  | 5.47µs | 10.44µs | 3 |
| react-pi-message-projection › react-pi: streaming tail projection › 5000 stable messages | 26.32µs |  |  | 26.15µs | 41.40µs | 3 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 1 chunks | 4.71µs |  |  | 4.71µs | 9.45µs | 3 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 101 chunks | 15.65µs |  |  | 15.47µs | 23.48µs | 3 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1 chunks | 45.93µs |  |  | 45.93µs | 81.98µs | 3 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1025 chunks | 197.77µs |  |  | 197.77µs | 294.09µs | 3 |
| thread-scaling › external-store thread: mount+unmount by message count › 10 messages | 4.511ms |  |  | 4.316ms | 5.846ms | 3 |
| thread-scaling › external-store thread: mount+unmount by message count › 100 messages | 25.414ms |  |  | 24.131ms | 39.046ms | 3 |
| thread-scaling › external-store thread: mount+unmount by message count › 1000 messages | 307.914ms |  |  | 291.569ms | 454.913ms | 3 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 10 messages | 350.73µs |  |  | 342.95µs | 578.42µs | 3 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 100 messages | 644.46µs |  |  | 644.46µs | 849.41µs | 3 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 1000 messages | 3.238ms |  |  | 3.022ms | 4.109ms | 3 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 10 messages | 411.54µs |  |  | 348.01µs | 570.10µs | 3 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 100 messages | 1.172ms |  |  | 1.094ms | 1.499ms | 3 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 1000 messages | 8.236ms |  |  | 8.236ms | 12.502ms | 3 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 10 messages | 324.16µs |  |  | 312.99µs | 602.66µs | 3 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 100 messages | 819.33µs |  |  | 819.33µs | 1.130ms | 3 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 1000 messages | 5.768ms |  |  | 5.366ms | 7.184ms | 3 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 10 messages | 158.44µs |  |  | 146.72µs | 305.27µs | 3 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 100 messages | 337.39µs |  |  | 337.39µs | 499.89µs | 3 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 1000 messages | 2.287ms |  |  | 2.287ms | 3.504ms | 3 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 10 messages | 11.09µs |  |  | 11.09µs | 17.23µs | 3 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 100 messages | 22.57µs |  |  | 22.57µs | 34.36µs | 3 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 1000 messages | 188.89µs |  |  | 188.89µs | 264.11µs | 3 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 10 messages | 386.77µs |  |  | 386.77µs | 603.87µs | 3 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 100 messages | 859.64µs |  |  | 859.64µs | 1.033ms | 3 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 1000 messages | 5.846ms |  |  | 5.711ms | 7.851ms | 3 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 1000 bytes | 154.36µs |  |  | 153.86µs | 252.92µs | 3 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 10000 bytes | 1.415ms |  |  | 1.402ms | 2.238ms | 3 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 5000 bytes | 713.29µs |  |  | 706.12µs | 1.126ms | 3 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 1000 bytes | 171.46µs |  |  | 171.46µs | 317.52µs | 3 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 10000 bytes | 1.527ms |  |  | 1.527ms | 2.668ms | 3 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 5000 bytes | 778.87µs |  |  | 778.87µs | 1.355ms | 3 |
| tool-args › assistant-stream: complete accumulated arguments (single delta) › 10,000 array elements | 245.59µs |  |  | 244.62µs | 344.25µs | 3 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 array entries | 16.735ms |  |  | 16.583ms | 25.737ms | 3 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 object entries | 657.399ms |  |  | 601.220ms | 657.399ms | 3 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 1000 bytes | 126.34µs |  |  | 124.54µs | 240.47µs | 3 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 10000 bytes | 1.070ms |  |  | 1.048ms | 1.979ms | 3 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 5000 bytes | 533.45µs |  |  | 532.26µs | 1.006ms | 3 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 10000 bytes | 147.95µs |  |  | 146.69µs | 209.86µs | 3 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 50000 bytes | 672.58µs |  |  | 672.58µs | 955.75µs | 3 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 10000 bytes | 152.32µs |  |  | 152.32µs | 228.44µs | 3 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 50000 bytes | 712.76µs |  |  | 712.76µs | 1.025ms | 3 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRoot | 2.319ms |  |  | 2.319ms | 3.417ms | 3 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootDeps | 2.364ms |  |  | 2.364ms | 3.476ms | 3 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootStable | 2.271ms |  |  | 2.271ms | 3.426ms | 3 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › react | 2.172ms |  |  | 2.167ms | 3.611ms | 3 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › tapRoot | 1.553ms |  |  | 1.473ms | 2.139ms | 3 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRoot | 2.216ms |  |  | 2.216ms | 3.278ms | 3 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootDeps | 2.203ms |  |  | 2.203ms | 3.271ms | 3 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootStable | 224.53µs |  |  | 224.53µs | 241.70µs | 3 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › react | 95.52µs |  |  | 95.38µs | 140.40µs | 3 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › tapRoot | 1.096ms |  |  | 1.096ms | 1.738ms | 3 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › deps | 1.257ms |  |  | 1.209ms | 1.857ms | 3 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › no-deps | 1.335ms |  |  | 1.307ms | 1.988ms | 3 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › deps | 30.16µs |  |  | 30.16µs | 50.20µs | 3 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › no-deps | 33.27µs |  |  | 32.16µs | 51.17µs | 3 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › deps | 48.65µs |  |  | 44.59µs | 67.12µs | 3 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › no-deps | 1.038ms |  |  | 982.67µs | 1.499ms | 3 |

informational; points come from different runners of the same class, so read trends, not single deltas.
