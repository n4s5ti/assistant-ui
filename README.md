## aui-perf nightly record

_6 points · 2026-12-16T00:31:17.874Z to 2026-12-20T10:16:05.806Z · latest runner: Intel(R) Xeon(R) 6973P-C · Node v26.13.0_

| bench | latest | Δ7d | Δ30d | min | max | points |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 chunks from one source stream | 524.94µs |  |  | 524.94µs | 887.56µs | 6 |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 controller.enqueue calls | 806.76µs |  |  | 789.34µs | 1.302ms | 6 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 16 deltas × 250 chars | 33.01µs |  |  | 31.84µs | 54.49µs | 6 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 250 deltas × 16 chars | 336.52µs |  |  | 336.52µs | 644.86µs | 6 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 4000 deltas × 1 char (per-token) | 5.347ms |  |  | 5.347ms | 9.994ms | 6 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 100 deltas | 155.00µs |  |  | 150.72µs | 273.91µs | 6 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 1000 deltas | 1.355ms |  |  | 1.355ms | 2.526ms | 6 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 4000 deltas | 5.375ms |  |  | 5.375ms | 9.949ms | 6 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 100 deltas | 5.90µs |  |  | 5.90µs | 10.48µs | 6 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 1000 deltas | 49.69µs |  |  | 49.69µs | 89.18µs | 6 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 4000 deltas | 202.41µs |  |  | 202.41µs | 346.26µs | 6 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 128 parts, distinct providers (stress) | 56.20µs |  |  | 54.97µs | 137.12µs | 6 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 16 parts, one repeated provider | 29.67µs |  |  | 28.35µs | 81.44µs | 6 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 2 parts, one repeated provider | 31.00µs |  |  | 31.00µs | 81.78µs | 6 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 512 parts, distinct providers (stress) | 205.10µs |  |  | 191.88µs | 309.65µs | 6 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 10 static tools | 41.76µs |  |  | 41.76µs | 74.28µs | 6 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 100 static tools | 445.73µs |  |  | 445.73µs | 681.76µs | 6 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 10 static tools | 5.87µs |  |  | 5.87µs | 9.76µs | 6 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 100 static tools | 49.28µs |  |  | 49.28µs | 80.94µs | 6 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 100 deltas | 426.10µs |  |  | 426.10µs | 765.22µs | 6 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 1000 deltas | 3.540ms |  |  | 3.540ms | 6.416ms | 6 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 4000 deltas | 13.942ms |  |  | 13.942ms | 25.369ms | 6 |
| data-stream › assistant-stream: data stream decode + accumulate, one tool-call start per part › 100 parts | 2.638ms |  |  | 2.452ms | 4.016ms | 6 |
| data-stream › assistant-stream: data stream decode + accumulate, one tool-call start per part › 2000 parts | 68.008ms |  |  | 61.238ms | 106.297ms | 6 |
| data-stream › assistant-stream: data stream decode + accumulate, one tool-call start per part › 500 parts | 13.008ms |  |  | 11.983ms | 17.837ms | 6 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 100 deltas | 201.71µs |  |  | 201.71µs | 365.44µs | 6 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 1000 deltas | 2.029ms |  |  | 1.998ms | 3.541ms | 6 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 4000 deltas | 8.058ms |  |  | 8.058ms | 13.994ms | 6 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 1000 messages, 6-part replies | 160.70µs |  |  | 160.70µs | 286.99µs | 6 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 5000 messages, 20-part replies | 1.387ms |  |  | 1.310ms | 2.076ms | 6 |
| external-message-conversion › core: external message reasoning continuations › 100 matches | 39.12µs |  |  | 39.12µs | 68.23µs | 6 |
| external-message-conversion › core: external message reasoning continuations › 1000 matches | 392.18µs |  |  | 392.18µs | 700.50µs | 6 |
| external-message-conversion › core: external message reasoning continuations › 5000 matches | 2.117ms |  |  | 2.117ms | 3.635ms | 6 |
| external-message-conversion › core: external message tool results › 100 matches | 50.40µs |  |  | 50.40µs | 79.39µs | 6 |
| external-message-conversion › core: external message tool results › 1000 matches | 500.48µs |  |  | 500.48µs | 798.60µs | 6 |
| external-message-conversion › core: external message tool results › 5000 matches | 2.700ms |  |  | 2.700ms | 4.179ms | 6 |
| external-message-conversion › core: external message unique tool calls › 100 matches | 25.27µs |  |  | 25.27µs | 41.86µs | 6 |
| external-message-conversion › core: external message unique tool calls › 1000 matches | 246.53µs |  |  | 246.53µs | 418.48µs | 6 |
| external-message-conversion › core: external message unique tool calls › 5000 matches | 1.336ms |  |  | 1.336ms | 2.204ms | 6 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 1 text parts | 0.16µs |  |  | 0.16µs | 0.28µs | 6 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 10 text parts | 0.28µs |  |  | 0.28µs | 0.47µs | 6 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 100 text parts | 1.50µs |  |  | 1.50µs | 2.68µs | 6 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 1 tool calls | 0.34µs |  |  | 0.34µs | 0.67µs | 6 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 10 tool calls | 2.11µs |  |  | 2.11µs | 3.50µs | 6 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 100 tool calls | 18.90µs |  |  | 18.90µs | 31.95µs | 6 |
| interactable-array-patches › core: id-keyed interactable array patches › 1000 items and patches | 109.88µs |  |  | 109.88µs | 142.01µs | 6 |
| interactable-array-patches › core: id-keyed interactable array patches › 5000 items and patches | 616.64µs |  |  | 608.39µs | 807.87µs | 6 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tilde runs on one line | 1.803ms |  |  | 1.803ms | 2.794ms | 6 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tildes after prose | 109.65µs |  |  | 109.65µs | 207.42µs | 6 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 triple-backtick spans on one line | 2.329ms |  |  | 2.329ms | 3.705ms | 6 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 5,000 code spans in one paragraph | 311.83µs |  |  | 311.83µs | 510.30µs | 6 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, mixed message, 100 sections | 495.77µs |  |  | 482.67µs | 708.78µs | 6 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tilde runs on one line | 5.339ms |  |  | 5.132ms | 7.932ms | 6 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tildes after prose | 446.27µs |  |  | 446.27µs | 982.77µs | 6 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 triple-backtick spans on one line | 13.321ms |  |  | 13.321ms | 24.196ms | 6 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 5,000 code spans in one paragraph | 2.159ms |  |  | 2.159ms | 3.688ms | 6 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, mixed message, 100 sections | 1.637ms |  |  | 1.637ms | 2.771ms | 6 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown | 1.844ms |  |  | 1.844ms | 3.073ms | 6 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown deferred | 2.156ms |  |  | 2.156ms | 3.330ms | 6 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown | 12.822ms |  |  | 12.822ms | 21.735ms | 6 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown deferred | 14.197ms |  |  | 14.197ms | 22.915ms | 6 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 1 paragraphs | 1.123ms |  |  | 1.104ms | 1.503ms | 6 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 10 paragraphs | 1.806ms |  |  | 1.806ms | 3.153ms | 6 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 50 paragraphs | 6.217ms |  |  | 6.217ms | 9.895ms | 6 |
| markdown-streaming › react-markdown: the same token with defer on › 1 paragraphs deferred | 1.530ms |  |  | 1.198ms | 1.530ms | 6 |
| markdown-streaming › react-markdown: the same token with defer on › 10 paragraphs deferred | 1.352ms |  |  | 1.352ms | 1.986ms | 6 |
| markdown-streaming › react-markdown: the same token with defer on › 50 paragraphs deferred | 3.018ms |  |  | 3.018ms | 4.933ms | 6 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 1000 character argument in 16-character deltas | 192.46µs |  |  | 180.32µs | 331.15µs | 6 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 10000 character argument in 16-character deltas | 1.497ms |  |  | 1.497ms | 2.800ms | 6 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 500 short object entries in 16-character deltas | 169.747ms |  |  | 169.747ms | 298.350ms | 6 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 50000 character argument in 16-character deltas | 7.905ms |  |  | 7.643ms | 13.122ms | 6 |
| react-pi-message-projection › react-pi: streaming tail projection › 10 stable messages | 1.15µs |  |  | 1.15µs | 2.36µs | 6 |
| react-pi-message-projection › react-pi: streaming tail projection › 1000 stable messages | 5.16µs |  |  | 5.16µs | 10.44µs | 6 |
| react-pi-message-projection › react-pi: streaming tail projection › 5000 stable messages | 25.08µs |  |  | 25.08µs | 41.40µs | 6 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 1 chunks | 4.43µs |  |  | 4.43µs | 9.45µs | 6 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 101 chunks | 14.67µs |  |  | 14.67µs | 23.48µs | 6 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1 chunks | 42.55µs |  |  | 42.55µs | 81.98µs | 6 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1025 chunks | 186.98µs |  |  | 186.98µs | 294.09µs | 6 |
| thread-scaling › external-store thread: mount+unmount by message count › 10 messages | 4.043ms |  |  | 4.043ms | 6.971ms | 6 |
| thread-scaling › external-store thread: mount+unmount by message count › 100 messages | 24.289ms |  |  | 24.131ms | 44.001ms | 6 |
| thread-scaling › external-store thread: mount+unmount by message count › 1000 messages | 297.345ms |  |  | 290.325ms | 481.051ms | 6 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 10 messages | 388.14µs |  |  | 342.95µs | 647.13µs | 6 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 100 messages | 655.03µs |  |  | 637.87µs | 981.39µs | 6 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 1000 messages | 3.163ms |  |  | 2.940ms | 4.238ms | 6 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 10 messages | 383.17µs |  |  | 348.01µs | 667.50µs | 6 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 100 messages | 1.211ms |  |  | 1.094ms | 1.499ms | 6 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 1000 messages | 8.176ms |  |  | 8.176ms | 14.045ms | 6 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 10 messages | 357.46µs |  |  | 312.99µs | 611.78µs | 6 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 100 messages | 956.98µs |  |  | 819.33µs | 1.130ms | 6 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 1000 messages | 5.437ms |  |  | 5.366ms | 7.211ms | 6 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 10 messages | 159.45µs |  |  | 146.72µs | 331.67µs | 6 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 100 messages | 395.75µs |  |  | 337.39µs | 536.31µs | 6 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 1000 messages | 2.377ms |  |  | 2.287ms | 3.504ms | 6 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 10 messages | 10.16µs |  |  | 10.16µs | 23.70µs | 6 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 100 messages | 20.83µs |  |  | 20.83µs | 41.60µs | 6 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 1000 messages | 197.84µs |  |  | 186.32µs | 267.99µs | 6 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 10 messages | 358.93µs |  |  | 358.93µs | 693.05µs | 6 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 100 messages | 866.79µs |  |  | 859.64µs | 1.154ms | 6 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 1000 messages | 5.726ms |  |  | 5.711ms | 7.882ms | 6 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 1000 bytes | 145.92µs |  |  | 145.92µs | 255.18µs | 6 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 10000 bytes | 1.328ms |  |  | 1.328ms | 2.238ms | 6 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 5000 bytes | 687.73µs |  |  | 687.73µs | 1.126ms | 6 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 1000 bytes | 162.30µs |  |  | 162.30µs | 317.52µs | 6 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 10000 bytes | 1.403ms |  |  | 1.403ms | 2.668ms | 6 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 5000 bytes | 721.68µs |  |  | 721.68µs | 1.355ms | 6 |
| tool-args › assistant-stream: complete accumulated arguments (single delta) › 10,000 array elements | 228.88µs |  |  | 228.88µs | 346.79µs | 6 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 array entries | 15.491ms |  |  | 15.491ms | 25.928ms | 6 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 object entries | 616.814ms |  |  | 601.220ms | 657.760ms | 6 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 1000 bytes | 125.51µs |  |  | 124.54µs | 240.47µs | 6 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 10000 bytes | 974.01µs |  |  | 974.01µs | 1.979ms | 6 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 5000 bytes | 505.56µs |  |  | 505.56µs | 1.006ms | 6 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 10000 bytes | 130.39µs |  |  | 130.39µs | 209.86µs | 6 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 50000 bytes | 619.87µs |  |  | 619.87µs | 955.75µs | 6 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 10000 bytes | 140.81µs |  |  | 140.81µs | 229.45µs | 6 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 50000 bytes | 654.71µs |  |  | 654.71µs | 1.025ms | 6 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRoot | 2.214ms |  |  | 2.214ms | 3.470ms | 6 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootDeps | 2.249ms |  |  | 2.249ms | 3.487ms | 6 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootStable | 2.168ms |  |  | 2.168ms | 3.433ms | 6 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › react | 2.067ms |  |  | 2.067ms | 3.663ms | 6 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › tapRoot | 1.503ms |  |  | 1.410ms | 2.158ms | 6 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRoot | 2.078ms |  |  | 2.078ms | 3.278ms | 6 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootDeps | 2.047ms |  |  | 2.047ms | 3.289ms | 6 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootStable | 163.36µs |  |  | 163.36µs | 241.70µs | 6 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › react | 82.94µs |  |  | 82.94µs | 146.29µs | 6 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › tapRoot | 1.071ms |  |  | 1.071ms | 1.750ms | 6 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › deps | 1.130ms |  |  | 1.130ms | 1.956ms | 6 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › no-deps | 1.245ms |  |  | 1.245ms | 2.031ms | 6 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › deps | 27.88µs |  |  | 27.88µs | 53.72µs | 6 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › no-deps | 30.34µs |  |  | 30.34µs | 53.96µs | 6 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › deps | 42.41µs |  |  | 42.41µs | 68.57µs | 6 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › no-deps | 958.07µs |  |  | 958.07µs | 1.552ms | 6 |

informational; points come from different runners of the same class, so read trends, not single deltas.
