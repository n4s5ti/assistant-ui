## aui-perf nightly record

_2 points · 2026-12-16T00:31:17.874Z to 2026-12-16T15:32:17.382Z · latest runner: Intel(R) Xeon(R) 6975P-C · Node v26.13.0_

| bench | latest | Δ7d | Δ30d | min | max | points |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 chunks from one source stream | 551.93µs |  |  | 551.93µs | 887.56µs | 2 |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 controller.enqueue calls | 793.85µs |  |  | 793.85µs | 1.302ms | 2 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 16 deltas × 250 chars | 33.00µs |  |  | 33.00µs | 54.49µs | 2 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 250 deltas × 16 chars | 359.48µs |  |  | 359.48µs | 644.86µs | 2 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 4000 deltas × 1 char (per-token) | 5.615ms |  |  | 5.615ms | 9.994ms | 2 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 100 deltas | 153.91µs |  |  | 153.91µs | 273.91µs | 2 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 1000 deltas | 1.382ms |  |  | 1.382ms | 2.526ms | 2 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 4000 deltas | 5.632ms |  |  | 5.632ms | 9.949ms | 2 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 100 deltas | 6.32µs |  |  | 6.32µs | 10.48µs | 2 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 1000 deltas | 52.97µs |  |  | 52.97µs | 89.18µs | 2 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 4000 deltas | 209.35µs |  |  | 209.35µs | 346.26µs | 2 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 128 parts, distinct providers (stress) | 55.10µs |  |  | 55.10µs | 103.30µs | 2 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 16 parts, one repeated provider | 31.28µs |  |  | 31.28µs | 61.04µs | 2 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 2 parts, one repeated provider | 31.65µs |  |  | 31.65µs | 58.40µs | 2 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 512 parts, distinct providers (stress) | 193.61µs |  |  | 193.61µs | 308.64µs | 2 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 10 static tools | 45.39µs |  |  | 45.39µs | 70.91µs | 2 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 100 static tools | 465.89µs |  |  | 465.89µs | 653.01µs | 2 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 10 static tools | 6.17µs |  |  | 6.17µs | 9.53µs | 2 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 100 static tools | 51.04µs |  |  | 51.04µs | 76.08µs | 2 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 100 deltas | 445.15µs |  |  | 445.15µs | 765.22µs | 2 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 1000 deltas | 3.690ms |  |  | 3.690ms | 6.416ms | 2 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 4000 deltas | 14.252ms |  |  | 14.252ms | 25.369ms | 2 |
| data-stream › assistant-stream: data stream decode + accumulate, one tool-call start per part › 100 parts | 2.482ms |  |  | 2.482ms | 3.752ms | 2 |
| data-stream › assistant-stream: data stream decode + accumulate, one tool-call start per part › 2000 parts | 61.238ms |  |  | 61.238ms | 106.297ms | 2 |
| data-stream › assistant-stream: data stream decode + accumulate, one tool-call start per part › 500 parts | 12.241ms |  |  | 12.241ms | 17.637ms | 2 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 100 deltas | 205.38µs |  |  | 205.38µs | 365.44µs | 2 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 1000 deltas | 2.025ms |  |  | 2.025ms | 3.541ms | 2 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 4000 deltas | 8.226ms |  |  | 8.226ms | 13.994ms | 2 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 1000 messages, 6-part replies | 201.44µs |  |  | 201.44µs | 286.99µs | 2 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 5000 messages, 20-part replies | 1.315ms |  |  | 1.315ms | 2.009ms | 2 |
| external-message-conversion › core: external message reasoning continuations › 100 matches | 42.16µs |  |  | 42.16µs | 64.72µs | 2 |
| external-message-conversion › core: external message reasoning continuations › 1000 matches | 418.47µs |  |  | 418.47µs | 644.41µs | 2 |
| external-message-conversion › core: external message reasoning continuations › 5000 matches | 2.273ms |  |  | 2.273ms | 3.439ms | 2 |
| external-message-conversion › core: external message tool results › 100 matches | 53.41µs |  |  | 53.41µs | 76.13µs | 2 |
| external-message-conversion › core: external message tool results › 1000 matches | 527.62µs |  |  | 527.62µs | 759.22µs | 2 |
| external-message-conversion › core: external message tool results › 5000 matches | 2.801ms |  |  | 2.801ms | 4.009ms | 2 |
| external-message-conversion › core: external message unique tool calls › 100 matches | 27.92µs |  |  | 27.92µs | 39.84µs | 2 |
| external-message-conversion › core: external message unique tool calls › 1000 matches | 262.72µs |  |  | 262.72µs | 382.51µs | 2 |
| external-message-conversion › core: external message unique tool calls › 5000 matches | 1.412ms |  |  | 1.412ms | 2.068ms | 2 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 1 text parts | 0.18µs |  |  | 0.18µs | 0.28µs | 2 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 10 text parts | 0.31µs |  |  | 0.31µs | 0.46µs | 2 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 100 text parts | 1.57µs |  |  | 1.57µs | 2.68µs | 2 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 1 tool calls | 0.38µs |  |  | 0.38µs | 0.63µs | 2 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 10 tool calls | 2.31µs |  |  | 2.31µs | 3.23µs | 2 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 100 tool calls | 19.69µs |  |  | 19.69µs | 29.36µs | 2 |
| interactable-array-patches › core: id-keyed interactable array patches › 1000 items and patches | 111.52µs |  |  | 111.52µs | 142.01µs | 2 |
| interactable-array-patches › core: id-keyed interactable array patches › 5000 items and patches | 620.20µs |  |  | 620.20µs | 801.88µs | 2 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tilde runs on one line | 1.960ms |  |  | 1.960ms | 2.730ms | 2 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tildes after prose | 118.93µs |  |  | 118.93µs | 207.42µs | 2 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 triple-backtick spans on one line | 2.546ms |  |  | 2.546ms | 3.543ms | 2 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 5,000 code spans in one paragraph | 343.18µs |  |  | 343.18µs | 506.67µs | 2 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, mixed message, 100 sections | 508.77µs |  |  | 508.77µs | 652.38µs | 2 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tilde runs on one line | 5.804ms |  |  | 5.804ms | 7.881ms | 2 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tildes after prose | 486.00µs |  |  | 486.00µs | 982.77µs | 2 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 triple-backtick spans on one line | 14.387ms |  |  | 14.387ms | 20.684ms | 2 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 5,000 code spans in one paragraph | 2.319ms |  |  | 2.319ms | 3.506ms | 2 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, mixed message, 100 sections | 1.792ms |  |  | 1.792ms | 2.468ms | 2 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown | 2.004ms |  |  | 2.004ms | 3.027ms | 2 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown deferred | 2.226ms |  |  | 2.226ms | 3.307ms | 2 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown | 13.372ms |  |  | 13.372ms | 21.735ms | 2 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown deferred | 14.800ms |  |  | 14.800ms | 22.915ms | 2 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 1 paragraphs | 1.104ms |  |  | 1.104ms | 1.378ms | 2 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 10 paragraphs | 1.878ms |  |  | 1.878ms | 2.966ms | 2 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 50 paragraphs | 6.434ms |  |  | 6.434ms | 9.703ms | 2 |
| markdown-streaming › react-markdown: the same token with defer on › 1 paragraphs deferred | 1.450ms |  |  | 1.198ms | 1.450ms | 2 |
| markdown-streaming › react-markdown: the same token with defer on › 10 paragraphs deferred | 1.356ms |  |  | 1.356ms | 1.923ms | 2 |
| markdown-streaming › react-markdown: the same token with defer on › 50 paragraphs deferred | 3.941ms |  |  | 3.941ms | 4.777ms | 2 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 1000 character argument in 16-character deltas | 195.71µs |  |  | 195.71µs | 331.15µs | 2 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 10000 character argument in 16-character deltas | 1.589ms |  |  | 1.589ms | 2.800ms | 2 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 500 short object entries in 16-character deltas | 182.422ms |  |  | 182.422ms | 278.709ms | 2 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 50000 character argument in 16-character deltas | 7.795ms |  |  | 7.795ms | 13.122ms | 2 |
| react-pi-message-projection › react-pi: streaming tail projection › 10 stable messages | 1.17µs |  |  | 1.17µs | 2.36µs | 2 |
| react-pi-message-projection › react-pi: streaming tail projection › 1000 stable messages | 5.47µs |  |  | 5.47µs | 10.44µs | 2 |
| react-pi-message-projection › react-pi: streaming tail projection › 5000 stable messages | 26.15µs |  |  | 26.15µs | 41.40µs | 2 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 1 chunks | 4.71µs |  |  | 4.71µs | 9.45µs | 2 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 101 chunks | 15.47µs |  |  | 15.47µs | 23.48µs | 2 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1 chunks | 45.97µs |  |  | 45.97µs | 81.98µs | 2 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1025 chunks | 201.45µs |  |  | 201.45µs | 294.09µs | 2 |
| thread-scaling › external-store thread: mount+unmount by message count › 10 messages | 4.316ms |  |  | 4.316ms | 5.846ms | 2 |
| thread-scaling › external-store thread: mount+unmount by message count › 100 messages | 24.131ms |  |  | 24.131ms | 39.046ms | 2 |
| thread-scaling › external-store thread: mount+unmount by message count › 1000 messages | 291.569ms |  |  | 291.569ms | 454.913ms | 2 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 10 messages | 342.95µs |  |  | 342.95µs | 578.42µs | 2 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 100 messages | 646.20µs |  |  | 646.20µs | 849.41µs | 2 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 1000 messages | 3.022ms |  |  | 3.022ms | 4.109ms | 2 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 10 messages | 348.01µs |  |  | 348.01µs | 570.10µs | 2 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 100 messages | 1.094ms |  |  | 1.094ms | 1.499ms | 2 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 1000 messages | 8.237ms |  |  | 8.237ms | 12.502ms | 2 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 10 messages | 312.99µs |  |  | 312.99µs | 602.66µs | 2 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 100 messages | 950.32µs |  |  | 950.32µs | 1.130ms | 2 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 1000 messages | 5.366ms |  |  | 5.366ms | 7.184ms | 2 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 10 messages | 146.72µs |  |  | 146.72µs | 305.27µs | 2 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 100 messages | 339.86µs |  |  | 339.86µs | 499.89µs | 2 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 1000 messages | 2.764ms |  |  | 2.764ms | 3.504ms | 2 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 10 messages | 11.22µs |  |  | 11.22µs | 17.23µs | 2 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 100 messages | 22.62µs |  |  | 22.62µs | 34.36µs | 2 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 1000 messages | 189.71µs |  |  | 189.71µs | 264.11µs | 2 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 10 messages | 399.21µs |  |  | 399.21µs | 603.87µs | 2 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 100 messages | 877.19µs |  |  | 877.19µs | 1.033ms | 2 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 1000 messages | 5.711ms |  |  | 5.711ms | 7.851ms | 2 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 1000 bytes | 153.86µs |  |  | 153.86µs | 252.92µs | 2 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 10000 bytes | 1.402ms |  |  | 1.402ms | 2.238ms | 2 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 5000 bytes | 706.12µs |  |  | 706.12µs | 1.126ms | 2 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 1000 bytes | 175.86µs |  |  | 175.86µs | 317.52µs | 2 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 10000 bytes | 1.542ms |  |  | 1.542ms | 2.668ms | 2 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 5000 bytes | 783.82µs |  |  | 783.82µs | 1.355ms | 2 |
| tool-args › assistant-stream: complete accumulated arguments (single delta) › 10,000 array elements | 244.62µs |  |  | 244.62µs | 344.25µs | 2 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 array entries | 16.583ms |  |  | 16.583ms | 25.737ms | 2 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 object entries | 646.628ms |  |  | 601.220ms | 646.628ms | 2 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 1000 bytes | 124.54µs |  |  | 124.54µs | 240.47µs | 2 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 10000 bytes | 1.048ms |  |  | 1.048ms | 1.979ms | 2 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 5000 bytes | 532.26µs |  |  | 532.26µs | 1.006ms | 2 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 10000 bytes | 146.69µs |  |  | 146.69µs | 209.86µs | 2 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 50000 bytes | 674.53µs |  |  | 674.53µs | 955.75µs | 2 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 10000 bytes | 152.45µs |  |  | 152.45µs | 228.44µs | 2 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 50000 bytes | 718.72µs |  |  | 718.72µs | 1.025ms | 2 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRoot | 2.351ms |  |  | 2.351ms | 3.417ms | 2 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootDeps | 2.375ms |  |  | 2.375ms | 3.476ms | 2 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootStable | 2.308ms |  |  | 2.308ms | 3.426ms | 2 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › react | 2.167ms |  |  | 2.167ms | 3.611ms | 2 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › tapRoot | 1.473ms |  |  | 1.473ms | 2.139ms | 2 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRoot | 2.235ms |  |  | 2.235ms | 3.278ms | 2 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootDeps | 2.210ms |  |  | 2.210ms | 3.271ms | 2 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootStable | 225.80µs |  |  | 225.80µs | 241.70µs | 2 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › react | 95.38µs |  |  | 95.38µs | 140.40µs | 2 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › tapRoot | 1.173ms |  |  | 1.173ms | 1.738ms | 2 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › deps | 1.209ms |  |  | 1.209ms | 1.857ms | 2 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › no-deps | 1.307ms |  |  | 1.307ms | 1.988ms | 2 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › deps | 30.30µs |  |  | 30.30µs | 50.20µs | 2 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › no-deps | 32.16µs |  |  | 32.16µs | 51.17µs | 2 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › deps | 44.59µs |  |  | 44.59µs | 67.12µs | 2 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › no-deps | 982.67µs |  |  | 982.67µs | 1.499ms | 2 |

informational; points come from different runners of the same class, so read trends, not single deltas.
