## aui-perf nightly record

_7 points · 2026-12-16T00:31:17.874Z to 2026-12-21T11:57:38.979Z · latest runner: INTEL(R) XEON(R) PLATINUM 8573C · Node v26.13.0_

| bench | latest | Δ7d | Δ30d | min | max | points |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 chunks from one source stream | 710.55µs |  |  | 524.94µs | 887.56µs | 7 |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 controller.enqueue calls | 1.071ms |  |  | 789.34µs | 1.302ms | 7 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 16 deltas × 250 chars | 50.22µs |  |  | 31.84µs | 54.49µs | 7 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 250 deltas × 16 chars | 603.45µs |  |  | 336.52µs | 644.86µs | 7 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 4000 deltas × 1 char (per-token) | 9.377ms |  |  | 5.347ms | 9.994ms | 7 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 100 deltas | 255.78µs |  |  | 150.72µs | 273.91µs | 7 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 1000 deltas | 2.380ms |  |  | 1.355ms | 2.526ms | 7 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 4000 deltas | 9.300ms |  |  | 5.375ms | 9.949ms | 7 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 100 deltas | 8.40µs |  |  | 5.90µs | 10.48µs | 7 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 1000 deltas | 69.24µs |  |  | 49.69µs | 89.18µs | 7 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 4000 deltas | 270.57µs |  |  | 202.41µs | 346.26µs | 7 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 128 parts, distinct providers (stress) | 81.27µs |  |  | 54.97µs | 137.12µs | 7 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 16 parts, one repeated provider | 42.78µs |  |  | 28.35µs | 81.44µs | 7 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 2 parts, one repeated provider | 41.05µs |  |  | 31.00µs | 81.78µs | 7 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 512 parts, distinct providers (stress) | 289.76µs |  |  | 191.88µs | 309.65µs | 7 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 10 static tools | 69.27µs |  |  | 41.76µs | 74.28µs | 7 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 100 static tools | 614.81µs |  |  | 445.73µs | 681.76µs | 7 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 10 static tools | 9.03µs |  |  | 5.87µs | 9.76µs | 7 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 100 static tools | 70.16µs |  |  | 49.28µs | 80.94µs | 7 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 100 deltas | 621.20µs |  |  | 426.10µs | 765.22µs | 7 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 1000 deltas | 5.006ms |  |  | 3.540ms | 6.416ms | 7 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 4000 deltas | 19.548ms |  |  | 13.942ms | 25.369ms | 7 |
| data-stream › assistant-stream: data stream decode + accumulate, one tool-call start per part › 100 parts | 3.579ms |  |  | 2.452ms | 4.016ms | 7 |
| data-stream › assistant-stream: data stream decode + accumulate, one tool-call start per part › 2000 parts | 86.822ms |  |  | 61.238ms | 106.297ms | 7 |
| data-stream › assistant-stream: data stream decode + accumulate, one tool-call start per part › 500 parts | 16.693ms |  |  | 11.983ms | 17.837ms | 7 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 100 deltas | 293.30µs |  |  | 201.71µs | 365.44µs | 7 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 1000 deltas | 2.849ms |  |  | 1.998ms | 3.541ms | 7 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 4000 deltas | 11.113ms |  |  | 8.058ms | 13.994ms | 7 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 1000 messages, 6-part replies | 198.21µs |  |  | 160.70µs | 286.99µs | 7 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 5000 messages, 20-part replies | 2.061ms |  |  | 1.310ms | 2.076ms | 7 |
| external-message-conversion › core: external message reasoning continuations › 100 matches | 58.58µs |  |  | 39.12µs | 68.23µs | 7 |
| external-message-conversion › core: external message reasoning continuations › 1000 matches | 589.16µs |  |  | 392.18µs | 700.50µs | 7 |
| external-message-conversion › core: external message reasoning continuations › 5000 matches | 3.004ms |  |  | 2.117ms | 3.635ms | 7 |
| external-message-conversion › core: external message tool results › 100 matches | 69.36µs |  |  | 50.40µs | 79.39µs | 7 |
| external-message-conversion › core: external message tool results › 1000 matches | 699.63µs |  |  | 500.48µs | 798.60µs | 7 |
| external-message-conversion › core: external message tool results › 5000 matches | 3.664ms |  |  | 2.700ms | 4.179ms | 7 |
| external-message-conversion › core: external message unique tool calls › 100 matches | 36.00µs |  |  | 25.27µs | 41.86µs | 7 |
| external-message-conversion › core: external message unique tool calls › 1000 matches | 345.10µs |  |  | 246.53µs | 418.48µs | 7 |
| external-message-conversion › core: external message unique tool calls › 5000 matches | 1.833ms |  |  | 1.336ms | 2.204ms | 7 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 1 text parts | 0.23µs |  |  | 0.16µs | 0.28µs | 7 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 10 text parts | 0.38µs |  |  | 0.28µs | 0.47µs | 7 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 100 text parts | 2.12µs |  |  | 1.50µs | 2.68µs | 7 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 1 tool calls | 0.54µs |  |  | 0.34µs | 0.67µs | 7 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 10 tool calls | 2.92µs |  |  | 2.11µs | 3.50µs | 7 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 100 tool calls | 26.23µs |  |  | 18.90µs | 31.95µs | 7 |
| interactable-array-patches › core: id-keyed interactable array patches › 1000 items and patches | 143.29µs |  |  | 109.88µs | 143.29µs | 7 |
| interactable-array-patches › core: id-keyed interactable array patches › 5000 items and patches | 824.35µs |  |  | 608.39µs | 824.35µs | 7 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tilde runs on one line | 2.743ms |  |  | 1.803ms | 2.794ms | 7 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tildes after prose | 211.05µs |  |  | 109.65µs | 211.05µs | 7 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 triple-backtick spans on one line | 3.601ms |  |  | 2.329ms | 3.705ms | 7 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 5,000 code spans in one paragraph | 446.60µs |  |  | 311.83µs | 510.30µs | 7 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, mixed message, 100 sections | 666.75µs |  |  | 482.67µs | 708.78µs | 7 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tilde runs on one line | 8.098ms |  |  | 5.132ms | 8.098ms | 7 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tildes after prose | 993.65µs |  |  | 446.27µs | 993.65µs | 7 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 triple-backtick spans on one line | 19.531ms |  |  | 13.321ms | 24.196ms | 7 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 5,000 code spans in one paragraph | 3.190ms |  |  | 2.159ms | 3.688ms | 7 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, mixed message, 100 sections | 2.466ms |  |  | 1.637ms | 2.771ms | 7 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown | 2.806ms |  |  | 1.844ms | 3.073ms | 7 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown deferred | 3.039ms |  |  | 2.156ms | 3.330ms | 7 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown | 18.999ms |  |  | 12.822ms | 21.735ms | 7 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown deferred | 20.282ms |  |  | 14.197ms | 22.915ms | 7 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 1 paragraphs | 1.502ms |  |  | 1.104ms | 1.503ms | 7 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 10 paragraphs | 2.914ms |  |  | 1.806ms | 3.153ms | 7 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 50 paragraphs | 8.805ms |  |  | 6.217ms | 9.895ms | 7 |
| markdown-streaming › react-markdown: the same token with defer on › 1 paragraphs deferred | 1.231ms |  |  | 1.198ms | 1.530ms | 7 |
| markdown-streaming › react-markdown: the same token with defer on › 10 paragraphs deferred | 1.762ms |  |  | 1.352ms | 1.986ms | 7 |
| markdown-streaming › react-markdown: the same token with defer on › 50 paragraphs deferred | 4.716ms |  |  | 3.018ms | 4.933ms | 7 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 1000 character argument in 16-character deltas | 287.53µs |  |  | 180.32µs | 331.15µs | 7 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 10000 character argument in 16-character deltas | 2.391ms |  |  | 1.497ms | 2.800ms | 7 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 500 short object entries in 16-character deltas | 255.817ms |  |  | 169.747ms | 298.350ms | 7 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 50000 character argument in 16-character deltas | 11.738ms |  |  | 7.643ms | 13.122ms | 7 |
| react-pi-message-projection › react-pi: streaming tail projection › 10 stable messages | 2.02µs |  |  | 1.15µs | 2.36µs | 7 |
| react-pi-message-projection › react-pi: streaming tail projection › 1000 stable messages | 7.99µs |  |  | 5.16µs | 10.44µs | 7 |
| react-pi-message-projection › react-pi: streaming tail projection › 5000 stable messages | 36.58µs |  |  | 25.08µs | 41.40µs | 7 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 1 chunks | 6.71µs |  |  | 4.43µs | 9.45µs | 7 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 101 chunks | 22.86µs |  |  | 14.67µs | 23.48µs | 7 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1 chunks | 64.41µs |  |  | 42.55µs | 81.98µs | 7 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1025 chunks | 221.31µs |  |  | 186.98µs | 294.09µs | 7 |
| thread-scaling › external-store thread: mount+unmount by message count › 10 messages | 5.763ms |  |  | 4.043ms | 6.971ms | 7 |
| thread-scaling › external-store thread: mount+unmount by message count › 100 messages | 34.611ms |  |  | 24.131ms | 44.001ms | 7 |
| thread-scaling › external-store thread: mount+unmount by message count › 1000 messages | 395.241ms |  |  | 290.325ms | 481.051ms | 7 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 10 messages | 474.61µs |  |  | 342.95µs | 647.13µs | 7 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 100 messages | 875.87µs |  |  | 637.87µs | 981.39µs | 7 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 1000 messages | 3.861ms |  |  | 2.940ms | 4.238ms | 7 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 10 messages | 473.58µs |  |  | 348.01µs | 667.50µs | 7 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 100 messages | 1.374ms |  |  | 1.094ms | 1.499ms | 7 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 1000 messages | 10.229ms |  |  | 8.176ms | 14.045ms | 7 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 10 messages | 427.40µs |  |  | 312.99µs | 611.78µs | 7 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 100 messages | 1.098ms |  |  | 819.33µs | 1.130ms | 7 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 1000 messages | 7.275ms |  |  | 5.366ms | 7.275ms | 7 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 10 messages | 206.96µs |  |  | 146.72µs | 331.67µs | 7 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 100 messages | 441.86µs |  |  | 337.39µs | 536.31µs | 7 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 1000 messages | 3.175ms |  |  | 2.287ms | 3.504ms | 7 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 10 messages | 15.86µs |  |  | 10.16µs | 23.70µs | 7 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 100 messages | 30.31µs |  |  | 20.83µs | 41.60µs | 7 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 1000 messages | 264.10µs |  |  | 186.32µs | 267.99µs | 7 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 10 messages | 526.31µs |  |  | 358.93µs | 693.05µs | 7 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 100 messages | 1.083ms |  |  | 859.64µs | 1.154ms | 7 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 1000 messages | 6.696ms |  |  | 5.711ms | 7.882ms | 7 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 1000 bytes | 224.55µs |  |  | 145.92µs | 255.18µs | 7 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 10000 bytes | 2.021ms |  |  | 1.328ms | 2.238ms | 7 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 5000 bytes | 1.019ms |  |  | 687.73µs | 1.126ms | 7 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 1000 bytes | 257.21µs |  |  | 162.30µs | 317.52µs | 7 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 10000 bytes | 2.329ms |  |  | 1.403ms | 2.668ms | 7 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 5000 bytes | 1.141ms |  |  | 721.68µs | 1.355ms | 7 |
| tool-args › assistant-stream: complete accumulated arguments (single delta) › 10,000 array elements | 330.49µs |  |  | 228.88µs | 346.79µs | 7 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 array entries | 22.386ms |  |  | 15.491ms | 25.928ms | 7 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 object entries | 840.119ms |  |  | 601.220ms | 840.119ms | 7 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 1000 bytes | 191.74µs |  |  | 124.54µs | 240.47µs | 7 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 10000 bytes | 1.575ms |  |  | 974.01µs | 1.979ms | 7 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 5000 bytes | 814.57µs |  |  | 505.56µs | 1.006ms | 7 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 10000 bytes | 188.49µs |  |  | 130.39µs | 209.86µs | 7 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 50000 bytes | 891.77µs |  |  | 619.87µs | 955.75µs | 7 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 10000 bytes | 210.44µs |  |  | 140.81µs | 229.45µs | 7 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 50000 bytes | 963.50µs |  |  | 654.71µs | 1.025ms | 7 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRoot | 3.070ms |  |  | 2.214ms | 3.470ms | 7 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootDeps | 3.045ms |  |  | 2.249ms | 3.487ms | 7 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootStable | 3.021ms |  |  | 2.168ms | 3.433ms | 7 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › react | 3.111ms |  |  | 2.067ms | 3.663ms | 7 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › tapRoot | 1.939ms |  |  | 1.410ms | 2.158ms | 7 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRoot | 2.882ms |  |  | 2.078ms | 3.278ms | 7 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootDeps | 2.863ms |  |  | 2.047ms | 3.289ms | 7 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootStable | 217.87µs |  |  | 163.36µs | 241.70µs | 7 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › react | 116.12µs |  |  | 82.94µs | 146.29µs | 7 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › tapRoot | 1.544ms |  |  | 1.071ms | 1.750ms | 7 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › deps | 1.738ms |  |  | 1.130ms | 1.956ms | 7 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › no-deps | 1.866ms |  |  | 1.245ms | 2.031ms | 7 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › deps | 43.64µs |  |  | 27.88µs | 53.72µs | 7 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › no-deps | 44.62µs |  |  | 30.34µs | 53.96µs | 7 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › deps | 66.76µs |  |  | 42.41µs | 68.57µs | 7 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › no-deps | 1.300ms |  |  | 958.07µs | 1.552ms | 7 |

informational; points come from different runners of the same class, so read trends, not single deltas.
