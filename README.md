## aui-perf nightly record

_1 points · 2026-12-16T00:31:17.874Z to 2026-12-16T00:31:17.874Z · latest runner: AMD EPYC 9V74 80-Core Processor · Node v26.13.0_

| bench | latest | Δ7d | Δ30d | min | max | points |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 chunks from one source stream | 887.56µs |  |  | 887.56µs | 887.56µs | 1 |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 controller.enqueue calls | 1.302ms |  |  | 1.302ms | 1.302ms | 1 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 16 deltas × 250 chars | 54.49µs |  |  | 54.49µs | 54.49µs | 1 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 250 deltas × 16 chars | 644.86µs |  |  | 644.86µs | 644.86µs | 1 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 4000 deltas × 1 char (per-token) | 9.994ms |  |  | 9.994ms | 9.994ms | 1 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 100 deltas | 273.91µs |  |  | 273.91µs | 273.91µs | 1 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 1000 deltas | 2.526ms |  |  | 2.526ms | 2.526ms | 1 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 4000 deltas | 9.949ms |  |  | 9.949ms | 9.949ms | 1 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 100 deltas | 10.48µs |  |  | 10.48µs | 10.48µs | 1 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 1000 deltas | 89.18µs |  |  | 89.18µs | 89.18µs | 1 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 4000 deltas | 346.26µs |  |  | 346.26µs | 346.26µs | 1 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 128 parts, distinct providers (stress) | 103.30µs |  |  | 103.30µs | 103.30µs | 1 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 16 parts, one repeated provider | 61.04µs |  |  | 61.04µs | 61.04µs | 1 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 2 parts, one repeated provider | 58.40µs |  |  | 58.40µs | 58.40µs | 1 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 512 parts, distinct providers (stress) | 308.64µs |  |  | 308.64µs | 308.64µs | 1 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 10 static tools | 70.91µs |  |  | 70.91µs | 70.91µs | 1 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 100 static tools | 653.01µs |  |  | 653.01µs | 653.01µs | 1 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 10 static tools | 9.53µs |  |  | 9.53µs | 9.53µs | 1 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 100 static tools | 76.08µs |  |  | 76.08µs | 76.08µs | 1 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 100 deltas | 765.22µs |  |  | 765.22µs | 765.22µs | 1 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 1000 deltas | 6.416ms |  |  | 6.416ms | 6.416ms | 1 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 4000 deltas | 25.369ms |  |  | 25.369ms | 25.369ms | 1 |
| data-stream › assistant-stream: data stream decode + accumulate, one tool-call start per part › 100 parts | 3.752ms |  |  | 3.752ms | 3.752ms | 1 |
| data-stream › assistant-stream: data stream decode + accumulate, one tool-call start per part › 2000 parts | 106.297ms |  |  | 106.297ms | 106.297ms | 1 |
| data-stream › assistant-stream: data stream decode + accumulate, one tool-call start per part › 500 parts | 17.637ms |  |  | 17.637ms | 17.637ms | 1 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 100 deltas | 365.44µs |  |  | 365.44µs | 365.44µs | 1 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 1000 deltas | 3.541ms |  |  | 3.541ms | 3.541ms | 1 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 4000 deltas | 13.994ms |  |  | 13.994ms | 13.994ms | 1 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 1000 messages, 6-part replies | 286.99µs |  |  | 286.99µs | 286.99µs | 1 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 5000 messages, 20-part replies | 2.009ms |  |  | 2.009ms | 2.009ms | 1 |
| external-message-conversion › core: external message reasoning continuations › 100 matches | 64.72µs |  |  | 64.72µs | 64.72µs | 1 |
| external-message-conversion › core: external message reasoning continuations › 1000 matches | 644.41µs |  |  | 644.41µs | 644.41µs | 1 |
| external-message-conversion › core: external message reasoning continuations › 5000 matches | 3.439ms |  |  | 3.439ms | 3.439ms | 1 |
| external-message-conversion › core: external message tool results › 100 matches | 76.13µs |  |  | 76.13µs | 76.13µs | 1 |
| external-message-conversion › core: external message tool results › 1000 matches | 759.22µs |  |  | 759.22µs | 759.22µs | 1 |
| external-message-conversion › core: external message tool results › 5000 matches | 4.009ms |  |  | 4.009ms | 4.009ms | 1 |
| external-message-conversion › core: external message unique tool calls › 100 matches | 39.84µs |  |  | 39.84µs | 39.84µs | 1 |
| external-message-conversion › core: external message unique tool calls › 1000 matches | 382.51µs |  |  | 382.51µs | 382.51µs | 1 |
| external-message-conversion › core: external message unique tool calls › 5000 matches | 2.068ms |  |  | 2.068ms | 2.068ms | 1 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 1 text parts | 0.28µs |  |  | 0.28µs | 0.28µs | 1 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 10 text parts | 0.46µs |  |  | 0.46µs | 0.46µs | 1 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 100 text parts | 2.68µs |  |  | 2.68µs | 2.68µs | 1 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 1 tool calls | 0.63µs |  |  | 0.63µs | 0.63µs | 1 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 10 tool calls | 3.23µs |  |  | 3.23µs | 3.23µs | 1 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 100 tool calls | 29.36µs |  |  | 29.36µs | 29.36µs | 1 |
| interactable-array-patches › core: id-keyed interactable array patches › 1000 items and patches | 142.01µs |  |  | 142.01µs | 142.01µs | 1 |
| interactable-array-patches › core: id-keyed interactable array patches › 5000 items and patches | 801.88µs |  |  | 801.88µs | 801.88µs | 1 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tilde runs on one line | 2.730ms |  |  | 2.730ms | 2.730ms | 1 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tildes after prose | 207.42µs |  |  | 207.42µs | 207.42µs | 1 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 triple-backtick spans on one line | 3.543ms |  |  | 3.543ms | 3.543ms | 1 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 5,000 code spans in one paragraph | 506.67µs |  |  | 506.67µs | 506.67µs | 1 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, mixed message, 100 sections | 652.38µs |  |  | 652.38µs | 652.38µs | 1 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tilde runs on one line | 7.881ms |  |  | 7.881ms | 7.881ms | 1 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tildes after prose | 982.77µs |  |  | 982.77µs | 982.77µs | 1 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 triple-backtick spans on one line | 20.684ms |  |  | 20.684ms | 20.684ms | 1 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 5,000 code spans in one paragraph | 3.506ms |  |  | 3.506ms | 3.506ms | 1 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, mixed message, 100 sections | 2.468ms |  |  | 2.468ms | 2.468ms | 1 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown | 3.027ms |  |  | 3.027ms | 3.027ms | 1 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown deferred | 3.307ms |  |  | 3.307ms | 3.307ms | 1 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown | 21.735ms |  |  | 21.735ms | 21.735ms | 1 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown deferred | 22.915ms |  |  | 22.915ms | 22.915ms | 1 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 1 paragraphs | 1.378ms |  |  | 1.378ms | 1.378ms | 1 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 10 paragraphs | 2.966ms |  |  | 2.966ms | 2.966ms | 1 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 50 paragraphs | 9.703ms |  |  | 9.703ms | 9.703ms | 1 |
| markdown-streaming › react-markdown: the same token with defer on › 1 paragraphs deferred | 1.198ms |  |  | 1.198ms | 1.198ms | 1 |
| markdown-streaming › react-markdown: the same token with defer on › 10 paragraphs deferred | 1.923ms |  |  | 1.923ms | 1.923ms | 1 |
| markdown-streaming › react-markdown: the same token with defer on › 50 paragraphs deferred | 4.777ms |  |  | 4.777ms | 4.777ms | 1 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 1000 character argument in 16-character deltas | 331.15µs |  |  | 331.15µs | 331.15µs | 1 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 10000 character argument in 16-character deltas | 2.800ms |  |  | 2.800ms | 2.800ms | 1 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 500 short object entries in 16-character deltas | 278.709ms |  |  | 278.709ms | 278.709ms | 1 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 50000 character argument in 16-character deltas | 13.122ms |  |  | 13.122ms | 13.122ms | 1 |
| react-pi-message-projection › react-pi: streaming tail projection › 10 stable messages | 2.36µs |  |  | 2.36µs | 2.36µs | 1 |
| react-pi-message-projection › react-pi: streaming tail projection › 1000 stable messages | 10.44µs |  |  | 10.44µs | 10.44µs | 1 |
| react-pi-message-projection › react-pi: streaming tail projection › 5000 stable messages | 41.40µs |  |  | 41.40µs | 41.40µs | 1 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 1 chunks | 9.45µs |  |  | 9.45µs | 9.45µs | 1 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 101 chunks | 23.48µs |  |  | 23.48µs | 23.48µs | 1 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1 chunks | 81.98µs |  |  | 81.98µs | 81.98µs | 1 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1025 chunks | 294.09µs |  |  | 294.09µs | 294.09µs | 1 |
| thread-scaling › external-store thread: mount+unmount by message count › 10 messages | 5.846ms |  |  | 5.846ms | 5.846ms | 1 |
| thread-scaling › external-store thread: mount+unmount by message count › 100 messages | 39.046ms |  |  | 39.046ms | 39.046ms | 1 |
| thread-scaling › external-store thread: mount+unmount by message count › 1000 messages | 454.913ms |  |  | 454.913ms | 454.913ms | 1 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 10 messages | 578.42µs |  |  | 578.42µs | 578.42µs | 1 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 100 messages | 849.41µs |  |  | 849.41µs | 849.41µs | 1 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 1000 messages | 4.109ms |  |  | 4.109ms | 4.109ms | 1 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 10 messages | 570.10µs |  |  | 570.10µs | 570.10µs | 1 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 100 messages | 1.499ms |  |  | 1.499ms | 1.499ms | 1 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 1000 messages | 12.502ms |  |  | 12.502ms | 12.502ms | 1 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 10 messages | 602.66µs |  |  | 602.66µs | 602.66µs | 1 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 100 messages | 1.130ms |  |  | 1.130ms | 1.130ms | 1 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 1000 messages | 7.184ms |  |  | 7.184ms | 7.184ms | 1 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 10 messages | 305.27µs |  |  | 305.27µs | 305.27µs | 1 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 100 messages | 499.89µs |  |  | 499.89µs | 499.89µs | 1 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 1000 messages | 3.504ms |  |  | 3.504ms | 3.504ms | 1 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 10 messages | 17.23µs |  |  | 17.23µs | 17.23µs | 1 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 100 messages | 34.36µs |  |  | 34.36µs | 34.36µs | 1 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 1000 messages | 264.11µs |  |  | 264.11µs | 264.11µs | 1 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 10 messages | 603.87µs |  |  | 603.87µs | 603.87µs | 1 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 100 messages | 1.033ms |  |  | 1.033ms | 1.033ms | 1 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 1000 messages | 7.851ms |  |  | 7.851ms | 7.851ms | 1 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 1000 bytes | 252.92µs |  |  | 252.92µs | 252.92µs | 1 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 10000 bytes | 2.238ms |  |  | 2.238ms | 2.238ms | 1 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 5000 bytes | 1.126ms |  |  | 1.126ms | 1.126ms | 1 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 1000 bytes | 317.52µs |  |  | 317.52µs | 317.52µs | 1 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 10000 bytes | 2.668ms |  |  | 2.668ms | 2.668ms | 1 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 5000 bytes | 1.355ms |  |  | 1.355ms | 1.355ms | 1 |
| tool-args › assistant-stream: complete accumulated arguments (single delta) › 10,000 array elements | 344.25µs |  |  | 344.25µs | 344.25µs | 1 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 array entries | 25.737ms |  |  | 25.737ms | 25.737ms | 1 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 object entries | 601.220ms |  |  | 601.220ms | 601.220ms | 1 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 1000 bytes | 240.47µs |  |  | 240.47µs | 240.47µs | 1 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 10000 bytes | 1.979ms |  |  | 1.979ms | 1.979ms | 1 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 5000 bytes | 1.006ms |  |  | 1.006ms | 1.006ms | 1 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 10000 bytes | 209.86µs |  |  | 209.86µs | 209.86µs | 1 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 50000 bytes | 955.75µs |  |  | 955.75µs | 955.75µs | 1 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 10000 bytes | 228.44µs |  |  | 228.44µs | 228.44µs | 1 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 50000 bytes | 1.025ms |  |  | 1.025ms | 1.025ms | 1 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRoot | 3.417ms |  |  | 3.417ms | 3.417ms | 1 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootDeps | 3.476ms |  |  | 3.476ms | 3.476ms | 1 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootStable | 3.426ms |  |  | 3.426ms | 3.426ms | 1 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › react | 3.611ms |  |  | 3.611ms | 3.611ms | 1 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › tapRoot | 2.139ms |  |  | 2.139ms | 2.139ms | 1 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRoot | 3.278ms |  |  | 3.278ms | 3.278ms | 1 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootDeps | 3.271ms |  |  | 3.271ms | 3.271ms | 1 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootStable | 241.70µs |  |  | 241.70µs | 241.70µs | 1 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › react | 140.40µs |  |  | 140.40µs | 140.40µs | 1 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › tapRoot | 1.738ms |  |  | 1.738ms | 1.738ms | 1 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › deps | 1.857ms |  |  | 1.857ms | 1.857ms | 1 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › no-deps | 1.988ms |  |  | 1.988ms | 1.988ms | 1 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › deps | 50.20µs |  |  | 50.20µs | 50.20µs | 1 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › no-deps | 51.17µs |  |  | 51.17µs | 51.17µs | 1 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › deps | 67.12µs |  |  | 67.12µs | 67.12µs | 1 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › no-deps | 1.499ms |  |  | 1.499ms | 1.499ms | 1 |

informational; points come from different runners of the same class, so read trends, not single deltas.
