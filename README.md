## aui-perf nightly record

_5 points · 2026-12-16T00:31:17.874Z to 2026-12-19T10:09:57.470Z · latest runner: Intel(R) Xeon(R) 6975P-C · Node v26.13.0_

| bench | latest | Δ7d | Δ30d | min | max | points |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 chunks from one source stream | 532.00µs |  |  | 532.00µs | 887.56µs | 5 |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 controller.enqueue calls | 789.34µs |  |  | 789.34µs | 1.302ms | 5 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 16 deltas × 250 chars | 31.84µs |  |  | 31.84µs | 54.49µs | 5 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 250 deltas × 16 chars | 354.82µs |  |  | 354.82µs | 644.86µs | 5 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 4000 deltas × 1 char (per-token) | 5.514ms |  |  | 5.514ms | 9.994ms | 5 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 100 deltas | 150.72µs |  |  | 150.72µs | 273.91µs | 5 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 1000 deltas | 1.374ms |  |  | 1.374ms | 2.526ms | 5 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 4000 deltas | 5.497ms |  |  | 5.497ms | 9.949ms | 5 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 100 deltas | 6.24µs |  |  | 6.24µs | 10.48µs | 5 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 1000 deltas | 52.22µs |  |  | 52.22µs | 89.18µs | 5 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 4000 deltas | 204.26µs |  |  | 204.26µs | 346.26µs | 5 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 128 parts, distinct providers (stress) | 54.97µs |  |  | 54.97µs | 137.12µs | 5 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 16 parts, one repeated provider | 28.35µs |  |  | 28.35µs | 81.44µs | 5 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 2 parts, one repeated provider | 31.26µs |  |  | 31.26µs | 81.78µs | 5 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 512 parts, distinct providers (stress) | 191.88µs |  |  | 191.88µs | 309.65µs | 5 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 10 static tools | 43.75µs |  |  | 43.75µs | 74.28µs | 5 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 100 static tools | 467.17µs |  |  | 465.89µs | 681.76µs | 5 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 10 static tools | 6.09µs |  |  | 6.09µs | 9.76µs | 5 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 100 static tools | 51.76µs |  |  | 51.04µs | 80.94µs | 5 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 100 deltas | 435.52µs |  |  | 435.52µs | 765.22µs | 5 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 1000 deltas | 3.693ms |  |  | 3.662ms | 6.416ms | 5 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 4000 deltas | 14.337ms |  |  | 14.252ms | 25.369ms | 5 |
| data-stream › assistant-stream: data stream decode + accumulate, one tool-call start per part › 100 parts | 2.452ms |  |  | 2.452ms | 4.016ms | 5 |
| data-stream › assistant-stream: data stream decode + accumulate, one tool-call start per part › 2000 parts | 61.481ms |  |  | 61.238ms | 106.297ms | 5 |
| data-stream › assistant-stream: data stream decode + accumulate, one tool-call start per part › 500 parts | 11.983ms |  |  | 11.983ms | 17.837ms | 5 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 100 deltas | 203.91µs |  |  | 203.91µs | 365.44µs | 5 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 1000 deltas | 1.998ms |  |  | 1.998ms | 3.541ms | 5 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 4000 deltas | 8.223ms |  |  | 8.223ms | 13.994ms | 5 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 1000 messages, 6-part replies | 200.86µs |  |  | 200.86µs | 286.99µs | 5 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 5000 messages, 20-part replies | 1.468ms |  |  | 1.310ms | 2.076ms | 5 |
| external-message-conversion › core: external message reasoning continuations › 100 matches | 41.82µs |  |  | 41.82µs | 68.23µs | 5 |
| external-message-conversion › core: external message reasoning continuations › 1000 matches | 417.20µs |  |  | 417.20µs | 700.50µs | 5 |
| external-message-conversion › core: external message reasoning continuations › 5000 matches | 2.243ms |  |  | 2.243ms | 3.635ms | 5 |
| external-message-conversion › core: external message tool results › 100 matches | 53.27µs |  |  | 52.84µs | 79.39µs | 5 |
| external-message-conversion › core: external message tool results › 1000 matches | 527.51µs |  |  | 526.65µs | 798.60µs | 5 |
| external-message-conversion › core: external message tool results › 5000 matches | 2.788ms |  |  | 2.788ms | 4.179ms | 5 |
| external-message-conversion › core: external message unique tool calls › 100 matches | 27.01µs |  |  | 27.01µs | 41.86µs | 5 |
| external-message-conversion › core: external message unique tool calls › 1000 matches | 252.56µs |  |  | 252.56µs | 418.48µs | 5 |
| external-message-conversion › core: external message unique tool calls › 5000 matches | 1.370ms |  |  | 1.370ms | 2.204ms | 5 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 1 text parts | 0.17µs |  |  | 0.17µs | 0.28µs | 5 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 10 text parts | 0.30µs |  |  | 0.30µs | 0.47µs | 5 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 100 text parts | 1.57µs |  |  | 1.57µs | 2.68µs | 5 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 1 tool calls | 0.37µs |  |  | 0.37µs | 0.67µs | 5 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 10 tool calls | 2.22µs |  |  | 2.22µs | 3.50µs | 5 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 100 tool calls | 19.75µs |  |  | 19.69µs | 31.95µs | 5 |
| interactable-array-patches › core: id-keyed interactable array patches › 1000 items and patches | 110.99µs |  |  | 110.99µs | 142.01µs | 5 |
| interactable-array-patches › core: id-keyed interactable array patches › 5000 items and patches | 608.39µs |  |  | 608.39µs | 807.87µs | 5 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tilde runs on one line | 1.996ms |  |  | 1.958ms | 2.794ms | 5 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tildes after prose | 118.65µs |  |  | 118.65µs | 207.42µs | 5 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 triple-backtick spans on one line | 2.542ms |  |  | 2.542ms | 3.705ms | 5 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 5,000 code spans in one paragraph | 335.67µs |  |  | 335.67µs | 510.30µs | 5 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, mixed message, 100 sections | 482.67µs |  |  | 482.67µs | 708.78µs | 5 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tilde runs on one line | 5.132ms |  |  | 5.132ms | 7.932ms | 5 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tildes after prose | 466.90µs |  |  | 466.90µs | 982.77µs | 5 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 triple-backtick spans on one line | 14.320ms |  |  | 14.320ms | 24.196ms | 5 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 5,000 code spans in one paragraph | 2.326ms |  |  | 2.319ms | 3.688ms | 5 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, mixed message, 100 sections | 1.727ms |  |  | 1.727ms | 2.771ms | 5 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown | 1.979ms |  |  | 1.979ms | 3.073ms | 5 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown deferred | 2.193ms |  |  | 2.193ms | 3.330ms | 5 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown | 13.383ms |  |  | 13.372ms | 21.735ms | 5 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown deferred | 14.718ms |  |  | 14.707ms | 22.915ms | 5 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 1 paragraphs | 1.108ms |  |  | 1.104ms | 1.503ms | 5 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 10 paragraphs | 1.821ms |  |  | 1.821ms | 3.153ms | 5 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 50 paragraphs | 6.304ms |  |  | 6.304ms | 9.895ms | 5 |
| markdown-streaming › react-markdown: the same token with defer on › 1 paragraphs deferred | 1.382ms |  |  | 1.198ms | 1.450ms | 5 |
| markdown-streaming › react-markdown: the same token with defer on › 10 paragraphs deferred | 1.367ms |  |  | 1.356ms | 1.986ms | 5 |
| markdown-streaming › react-markdown: the same token with defer on › 50 paragraphs deferred | 3.930ms |  |  | 3.731ms | 4.933ms | 5 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 1000 character argument in 16-character deltas | 180.32µs |  |  | 180.32µs | 331.15µs | 5 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 10000 character argument in 16-character deltas | 1.545ms |  |  | 1.545ms | 2.800ms | 5 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 500 short object entries in 16-character deltas | 180.374ms |  |  | 180.374ms | 298.350ms | 5 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 50000 character argument in 16-character deltas | 7.643ms |  |  | 7.643ms | 13.122ms | 5 |
| react-pi-message-projection › react-pi: streaming tail projection › 10 stable messages | 1.19µs |  |  | 1.17µs | 2.36µs | 5 |
| react-pi-message-projection › react-pi: streaming tail projection › 1000 stable messages | 5.40µs |  |  | 5.40µs | 10.44µs | 5 |
| react-pi-message-projection › react-pi: streaming tail projection › 5000 stable messages | 26.76µs |  |  | 26.15µs | 41.40µs | 5 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 1 chunks | 4.71µs |  |  | 4.71µs | 9.45µs | 5 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 101 chunks | 15.52µs |  |  | 15.47µs | 23.48µs | 5 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1 chunks | 45.77µs |  |  | 45.77µs | 81.98µs | 5 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1025 chunks | 199.50µs |  |  | 197.77µs | 294.09µs | 5 |
| thread-scaling › external-store thread: mount+unmount by message count › 10 messages | 4.170ms |  |  | 4.170ms | 6.971ms | 5 |
| thread-scaling › external-store thread: mount+unmount by message count › 100 messages | 25.133ms |  |  | 24.131ms | 44.001ms | 5 |
| thread-scaling › external-store thread: mount+unmount by message count › 1000 messages | 290.325ms |  |  | 290.325ms | 481.051ms | 5 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 10 messages | 417.42µs |  |  | 342.95µs | 647.13µs | 5 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 100 messages | 637.87µs |  |  | 637.87µs | 981.39µs | 5 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 1000 messages | 2.940ms |  |  | 2.940ms | 4.238ms | 5 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 10 messages | 373.71µs |  |  | 348.01µs | 667.50µs | 5 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 100 messages | 1.189ms |  |  | 1.094ms | 1.499ms | 5 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 1000 messages | 8.338ms |  |  | 8.236ms | 14.045ms | 5 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 10 messages | 369.40µs |  |  | 312.99µs | 611.78µs | 5 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 100 messages | 929.00µs |  |  | 819.33µs | 1.130ms | 5 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 1000 messages | 5.558ms |  |  | 5.366ms | 7.211ms | 5 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 10 messages | 159.54µs |  |  | 146.72µs | 331.67µs | 5 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 100 messages | 399.70µs |  |  | 337.39µs | 536.31µs | 5 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 1000 messages | 2.767ms |  |  | 2.287ms | 3.504ms | 5 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 10 messages | 10.83µs |  |  | 10.83µs | 23.70µs | 5 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 100 messages | 22.50µs |  |  | 22.50µs | 41.60µs | 5 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 1000 messages | 186.32µs |  |  | 186.32µs | 267.99µs | 5 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 10 messages | 396.23µs |  |  | 386.77µs | 693.05µs | 5 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 100 messages | 869.94µs |  |  | 859.64µs | 1.154ms | 5 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 1000 messages | 5.752ms |  |  | 5.711ms | 7.882ms | 5 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 1000 bytes | 152.46µs |  |  | 152.46µs | 255.18µs | 5 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 10000 bytes | 1.407ms |  |  | 1.402ms | 2.238ms | 5 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 5000 bytes | 705.91µs |  |  | 705.91µs | 1.126ms | 5 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 1000 bytes | 175.51µs |  |  | 171.46µs | 317.52µs | 5 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 10000 bytes | 1.547ms |  |  | 1.527ms | 2.668ms | 5 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 5000 bytes | 791.08µs |  |  | 778.87µs | 1.355ms | 5 |
| tool-args › assistant-stream: complete accumulated arguments (single delta) › 10,000 array elements | 242.25µs |  |  | 242.25µs | 346.79µs | 5 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 array entries | 16.517ms |  |  | 16.517ms | 25.928ms | 5 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 object entries | 630.354ms |  |  | 601.220ms | 657.760ms | 5 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 1000 bytes | 128.84µs |  |  | 124.54µs | 240.47µs | 5 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 10000 bytes | 1.072ms |  |  | 1.048ms | 1.979ms | 5 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 5000 bytes | 549.33µs |  |  | 532.26µs | 1.006ms | 5 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 10000 bytes | 142.71µs |  |  | 142.71µs | 209.86µs | 5 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 50000 bytes | 667.20µs |  |  | 667.20µs | 955.75µs | 5 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 10000 bytes | 152.43µs |  |  | 152.32µs | 229.45µs | 5 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 50000 bytes | 713.01µs |  |  | 712.76µs | 1.025ms | 5 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRoot | 2.221ms |  |  | 2.221ms | 3.470ms | 5 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootDeps | 2.290ms |  |  | 2.290ms | 3.487ms | 5 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootStable | 2.197ms |  |  | 2.197ms | 3.433ms | 5 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › react | 2.167ms |  |  | 2.167ms | 3.663ms | 5 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › tapRoot | 1.410ms |  |  | 1.410ms | 2.158ms | 5 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRoot | 2.119ms |  |  | 2.119ms | 3.278ms | 5 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootDeps | 2.056ms |  |  | 2.056ms | 3.289ms | 5 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootStable | 220.31µs |  |  | 220.31µs | 241.70µs | 5 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › react | 94.33µs |  |  | 94.33µs | 146.29µs | 5 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › tapRoot | 1.113ms |  |  | 1.096ms | 1.750ms | 5 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › deps | 1.205ms |  |  | 1.205ms | 1.956ms | 5 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › no-deps | 1.287ms |  |  | 1.287ms | 2.031ms | 5 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › deps | 30.03µs |  |  | 30.03µs | 53.72µs | 5 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › no-deps | 31.89µs |  |  | 31.89µs | 53.96µs | 5 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › deps | 43.79µs |  |  | 43.79µs | 68.57µs | 5 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › no-deps | 1.021ms |  |  | 982.67µs | 1.552ms | 5 |

informational; points come from different runners of the same class, so read trends, not single deltas.
