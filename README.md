## aui-perf nightly record

_4 points · 2026-12-16T00:31:17.874Z to 2026-12-18T10:41:35.988Z · latest runner: AMD EPYC 7763 64-Core Processor · Node v26.13.0_

| bench | latest | Δ7d | Δ30d | min | max | points |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 chunks from one source stream | 851.95µs |  |  | 551.93µs | 887.56µs | 4 |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 controller.enqueue calls | 1.235ms |  |  | 793.85µs | 1.302ms | 4 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 16 deltas × 250 chars | 54.40µs |  |  | 33.00µs | 54.49µs | 4 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 250 deltas × 16 chars | 615.90µs |  |  | 359.48µs | 644.86µs | 4 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 4000 deltas × 1 char (per-token) | 9.504ms |  |  | 5.615ms | 9.994ms | 4 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 100 deltas | 266.46µs |  |  | 153.91µs | 273.91µs | 4 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 1000 deltas | 2.412ms |  |  | 1.382ms | 2.526ms | 4 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 4000 deltas | 9.450ms |  |  | 5.632ms | 9.949ms | 4 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 100 deltas | 9.58µs |  |  | 6.32µs | 10.48µs | 4 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 1000 deltas | 86.11µs |  |  | 52.97µs | 89.18µs | 4 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 4000 deltas | 339.32µs |  |  | 209.35µs | 346.26µs | 4 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 128 parts, distinct providers (stress) | 137.12µs |  |  | 55.10µs | 137.12µs | 4 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 16 parts, one repeated provider | 81.44µs |  |  | 31.28µs | 81.44µs | 4 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 2 parts, one repeated provider | 81.78µs |  |  | 31.65µs | 81.78µs | 4 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 512 parts, distinct providers (stress) | 309.65µs |  |  | 193.61µs | 309.65µs | 4 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 10 static tools | 74.28µs |  |  | 45.39µs | 74.28µs | 4 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 100 static tools | 681.76µs |  |  | 465.89µs | 681.76µs | 4 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 10 static tools | 9.76µs |  |  | 6.17µs | 9.76µs | 4 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 100 static tools | 80.94µs |  |  | 51.04µs | 80.94µs | 4 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 100 deltas | 751.66µs |  |  | 437.56µs | 765.22µs | 4 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 1000 deltas | 5.993ms |  |  | 3.662ms | 6.416ms | 4 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 4000 deltas | 23.585ms |  |  | 14.252ms | 25.369ms | 4 |
| data-stream › assistant-stream: data stream decode + accumulate, one tool-call start per part › 100 parts | 4.016ms |  |  | 2.482ms | 4.016ms | 4 |
| data-stream › assistant-stream: data stream decode + accumulate, one tool-call start per part › 2000 parts | 105.146ms |  |  | 61.238ms | 106.297ms | 4 |
| data-stream › assistant-stream: data stream decode + accumulate, one tool-call start per part › 500 parts | 17.837ms |  |  | 12.241ms | 17.837ms | 4 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 100 deltas | 346.33µs |  |  | 205.38µs | 365.44µs | 4 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 1000 deltas | 3.277ms |  |  | 2.025ms | 3.541ms | 4 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 4000 deltas | 13.055ms |  |  | 8.226ms | 13.994ms | 4 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 1000 messages, 6-part replies | 277.41µs |  |  | 201.44µs | 286.99µs | 4 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 5000 messages, 20-part replies | 2.076ms |  |  | 1.310ms | 2.076ms | 4 |
| external-message-conversion › core: external message reasoning continuations › 100 matches | 68.23µs |  |  | 41.94µs | 68.23µs | 4 |
| external-message-conversion › core: external message reasoning continuations › 1000 matches | 700.50µs |  |  | 418.47µs | 700.50µs | 4 |
| external-message-conversion › core: external message reasoning continuations › 5000 matches | 3.635ms |  |  | 2.273ms | 3.635ms | 4 |
| external-message-conversion › core: external message tool results › 100 matches | 79.39µs |  |  | 52.84µs | 79.39µs | 4 |
| external-message-conversion › core: external message tool results › 1000 matches | 798.60µs |  |  | 526.65µs | 798.60µs | 4 |
| external-message-conversion › core: external message tool results › 5000 matches | 4.179ms |  |  | 2.801ms | 4.179ms | 4 |
| external-message-conversion › core: external message unique tool calls › 100 matches | 41.86µs |  |  | 27.14µs | 41.86µs | 4 |
| external-message-conversion › core: external message unique tool calls › 1000 matches | 418.48µs |  |  | 255.44µs | 418.48µs | 4 |
| external-message-conversion › core: external message unique tool calls › 5000 matches | 2.204ms |  |  | 1.382ms | 2.204ms | 4 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 1 text parts | 0.28µs |  |  | 0.17µs | 0.28µs | 4 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 10 text parts | 0.47µs |  |  | 0.30µs | 0.47µs | 4 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 100 text parts | 2.44µs |  |  | 1.57µs | 2.68µs | 4 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 1 tool calls | 0.67µs |  |  | 0.38µs | 0.67µs | 4 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 10 tool calls | 3.50µs |  |  | 2.27µs | 3.50µs | 4 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 100 tool calls | 31.95µs |  |  | 19.69µs | 31.95µs | 4 |
| interactable-array-patches › core: id-keyed interactable array patches › 1000 items and patches | 141.65µs |  |  | 111.52µs | 142.01µs | 4 |
| interactable-array-patches › core: id-keyed interactable array patches › 5000 items and patches | 807.87µs |  |  | 620.20µs | 807.87µs | 4 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tilde runs on one line | 2.794ms |  |  | 1.958ms | 2.794ms | 4 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tildes after prose | 206.70µs |  |  | 118.75µs | 207.42µs | 4 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 triple-backtick spans on one line | 3.705ms |  |  | 2.546ms | 3.705ms | 4 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 5,000 code spans in one paragraph | 510.30µs |  |  | 343.18µs | 510.30µs | 4 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, mixed message, 100 sections | 708.78µs |  |  | 490.03µs | 708.78µs | 4 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tilde runs on one line | 7.932ms |  |  | 5.804ms | 7.932ms | 4 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tildes after prose | 931.87µs |  |  | 483.02µs | 982.77µs | 4 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 triple-backtick spans on one line | 24.196ms |  |  | 14.387ms | 24.196ms | 4 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 5,000 code spans in one paragraph | 3.688ms |  |  | 2.319ms | 3.688ms | 4 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, mixed message, 100 sections | 2.771ms |  |  | 1.784ms | 2.771ms | 4 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown | 3.073ms |  |  | 2.004ms | 3.073ms | 4 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown deferred | 3.330ms |  |  | 2.223ms | 3.330ms | 4 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown | 20.844ms |  |  | 13.372ms | 21.735ms | 4 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown deferred | 22.402ms |  |  | 14.707ms | 22.915ms | 4 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 1 paragraphs | 1.503ms |  |  | 1.104ms | 1.503ms | 4 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 10 paragraphs | 3.153ms |  |  | 1.878ms | 3.153ms | 4 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 50 paragraphs | 9.895ms |  |  | 6.434ms | 9.895ms | 4 |
| markdown-streaming › react-markdown: the same token with defer on › 1 paragraphs deferred | 1.203ms |  |  | 1.198ms | 1.450ms | 4 |
| markdown-streaming › react-markdown: the same token with defer on › 10 paragraphs deferred | 1.986ms |  |  | 1.356ms | 1.986ms | 4 |
| markdown-streaming › react-markdown: the same token with defer on › 50 paragraphs deferred | 4.933ms |  |  | 3.731ms | 4.933ms | 4 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 1000 character argument in 16-character deltas | 320.22µs |  |  | 195.71µs | 331.15µs | 4 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 10000 character argument in 16-character deltas | 2.622ms |  |  | 1.589ms | 2.800ms | 4 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 500 short object entries in 16-character deltas | 298.350ms |  |  | 182.422ms | 298.350ms | 4 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 50000 character argument in 16-character deltas | 12.533ms |  |  | 7.795ms | 13.122ms | 4 |
| react-pi-message-projection › react-pi: streaming tail projection › 10 stable messages | 2.27µs |  |  | 1.17µs | 2.36µs | 4 |
| react-pi-message-projection › react-pi: streaming tail projection › 1000 stable messages | 9.02µs |  |  | 5.47µs | 10.44µs | 4 |
| react-pi-message-projection › react-pi: streaming tail projection › 5000 stable messages | 39.88µs |  |  | 26.15µs | 41.40µs | 4 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 1 chunks | 6.42µs |  |  | 4.71µs | 9.45µs | 4 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 101 chunks | 19.82µs |  |  | 15.47µs | 23.48µs | 4 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1 chunks | 62.81µs |  |  | 45.93µs | 81.98µs | 4 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1025 chunks | 270.43µs |  |  | 197.77µs | 294.09µs | 4 |
| thread-scaling › external-store thread: mount+unmount by message count › 10 messages | 6.971ms |  |  | 4.316ms | 6.971ms | 4 |
| thread-scaling › external-store thread: mount+unmount by message count › 100 messages | 44.001ms |  |  | 24.131ms | 44.001ms | 4 |
| thread-scaling › external-store thread: mount+unmount by message count › 1000 messages | 481.051ms |  |  | 291.569ms | 481.051ms | 4 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 10 messages | 647.13µs |  |  | 342.95µs | 647.13µs | 4 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 100 messages | 981.39µs |  |  | 644.46µs | 981.39µs | 4 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 1000 messages | 4.238ms |  |  | 3.022ms | 4.238ms | 4 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 10 messages | 667.50µs |  |  | 348.01µs | 667.50µs | 4 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 100 messages | 1.411ms |  |  | 1.094ms | 1.499ms | 4 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 1000 messages | 14.045ms |  |  | 8.236ms | 14.045ms | 4 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 10 messages | 611.78µs |  |  | 312.99µs | 611.78µs | 4 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 100 messages | 1.090ms |  |  | 819.33µs | 1.130ms | 4 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 1000 messages | 7.211ms |  |  | 5.366ms | 7.211ms | 4 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 10 messages | 331.67µs |  |  | 146.72µs | 331.67µs | 4 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 100 messages | 536.31µs |  |  | 337.39µs | 536.31µs | 4 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 1000 messages | 3.268ms |  |  | 2.287ms | 3.504ms | 4 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 10 messages | 23.70µs |  |  | 11.09µs | 23.70µs | 4 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 100 messages | 41.60µs |  |  | 22.57µs | 41.60µs | 4 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 1000 messages | 267.99µs |  |  | 188.89µs | 267.99µs | 4 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 10 messages | 693.05µs |  |  | 386.77µs | 693.05µs | 4 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 100 messages | 1.154ms |  |  | 859.64µs | 1.154ms | 4 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 1000 messages | 7.882ms |  |  | 5.711ms | 7.882ms | 4 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 1000 bytes | 255.18µs |  |  | 153.86µs | 255.18µs | 4 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 10000 bytes | 2.188ms |  |  | 1.402ms | 2.238ms | 4 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 5000 bytes | 1.105ms |  |  | 706.12µs | 1.126ms | 4 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 1000 bytes | 310.50µs |  |  | 171.46µs | 317.52µs | 4 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 10000 bytes | 2.547ms |  |  | 1.527ms | 2.668ms | 4 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 5000 bytes | 1.290ms |  |  | 778.87µs | 1.355ms | 4 |
| tool-args › assistant-stream: complete accumulated arguments (single delta) › 10,000 array elements | 346.79µs |  |  | 244.62µs | 346.79µs | 4 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 array entries | 25.928ms |  |  | 16.583ms | 25.928ms | 4 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 object entries | 657.760ms |  |  | 601.220ms | 657.760ms | 4 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 1000 bytes | 235.63µs |  |  | 124.54µs | 240.47µs | 4 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 10000 bytes | 1.844ms |  |  | 1.048ms | 1.979ms | 4 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 5000 bytes | 943.40µs |  |  | 532.26µs | 1.006ms | 4 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 10000 bytes | 206.29µs |  |  | 146.69µs | 209.86µs | 4 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 50000 bytes | 939.94µs |  |  | 672.58µs | 955.75µs | 4 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 10000 bytes | 229.45µs |  |  | 152.32µs | 229.45µs | 4 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 50000 bytes | 1.008ms |  |  | 712.76µs | 1.025ms | 4 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRoot | 3.470ms |  |  | 2.319ms | 3.470ms | 4 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootDeps | 3.487ms |  |  | 2.364ms | 3.487ms | 4 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootStable | 3.433ms |  |  | 2.271ms | 3.433ms | 4 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › react | 3.663ms |  |  | 2.167ms | 3.663ms | 4 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › tapRoot | 2.158ms |  |  | 1.473ms | 2.158ms | 4 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRoot | 3.276ms |  |  | 2.216ms | 3.278ms | 4 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootDeps | 3.289ms |  |  | 2.203ms | 3.289ms | 4 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootStable | 239.04µs |  |  | 224.53µs | 241.70µs | 4 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › react | 146.29µs |  |  | 95.38µs | 146.29µs | 4 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › tapRoot | 1.750ms |  |  | 1.096ms | 1.750ms | 4 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › deps | 1.956ms |  |  | 1.209ms | 1.956ms | 4 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › no-deps | 2.031ms |  |  | 1.307ms | 2.031ms | 4 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › deps | 53.72µs |  |  | 30.16µs | 53.72µs | 4 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › no-deps | 53.96µs |  |  | 32.16µs | 53.96µs | 4 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › deps | 68.57µs |  |  | 44.59µs | 68.57µs | 4 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › no-deps | 1.552ms |  |  | 982.67µs | 1.552ms | 4 |

informational; points come from different runners of the same class, so read trends, not single deltas.
