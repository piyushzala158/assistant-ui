## aui-perf nightly record

_5 points · 2026-12-14T20:55:22.506Z to 2026-12-18T10:38:29.994Z · latest runner: AMD EPYC 9V45 96-Core Processor · Node v26.14.0_

| bench | latest | Δ7d | Δ30d | min | max | points |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 chunks from one source stream | 449.04µs |  |  | 435.25µs | 834.30µs | 5 |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 controller.enqueue calls | 716.59µs |  |  | 710.23µs | 1.253ms | 5 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 16 deltas × 250 chars | 31.93µs |  |  | 31.93µs | 55.69µs | 5 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 250 deltas × 16 chars | 352.01µs |  |  | 352.01µs | 617.90µs | 5 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 4000 deltas × 1 char (per-token) | 5.452ms |  |  | 5.452ms | 9.492ms | 5 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 100 deltas | 150.78µs |  |  | 147.75µs | 272.59µs | 5 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 1000 deltas | 1.400ms |  |  | 1.371ms | 2.383ms | 5 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 4000 deltas | 5.513ms |  |  | 5.461ms | 9.403ms | 5 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 100 deltas | 5.56µs |  |  | 5.28µs | 9.50µs | 5 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 1000 deltas | 45.69µs |  |  | 44.25µs | 84.58µs | 5 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 4000 deltas | 175.71µs |  |  | 170.37µs | 336.60µs | 5 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 128 parts, distinct providers (stress) | 54.06µs |  |  | 52.62µs | 139.22µs | 5 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 16 parts, one repeated provider | 28.80µs |  |  | 26.72µs | 93.51µs | 5 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 2 parts, one repeated provider | 30.89µs |  |  | 30.89µs | 92.10µs | 5 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 512 parts, distinct providers (stress) | 161.61µs |  |  | 161.61µs | 353.51µs | 5 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 10 static tools | 41.77µs |  |  | 41.14µs | 72.06µs | 5 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 100 static tools | 465.26µs |  |  | 446.55µs | 768.53µs | 5 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 10 static tools | 5.94µs |  |  | 5.80µs | 10.55µs | 5 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 100 static tools | 47.74µs |  |  | 47.66µs | 85.26µs | 5 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 100 deltas | 382.15µs |  |  | 370.44µs | 742.07µs | 5 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 1000 deltas | 3.401ms |  |  | 3.358ms | 5.855ms | 5 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 4000 deltas | 13.545ms |  |  | 13.419ms | 23.178ms | 5 |
| data-stream › assistant-stream: data stream decode + accumulate, one tool-call start per part › 100 parts | 2.064ms |  |  | 2.064ms | 3.775ms | 5 |
| data-stream › assistant-stream: data stream decode + accumulate, one tool-call start per part › 2000 parts | 66.895ms |  |  | 61.260ms | 102.121ms | 5 |
| data-stream › assistant-stream: data stream decode + accumulate, one tool-call start per part › 500 parts | 11.256ms |  |  | 11.256ms | 17.464ms | 5 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 100 deltas | 176.05µs |  |  | 170.85µs | 304.20µs | 5 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 1000 deltas | 1.710ms |  |  | 1.612ms | 2.881ms | 5 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 4000 deltas | 6.804ms |  |  | 6.322ms | 11.378ms | 5 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 1000 messages, 6-part replies | 156.62µs |  |  | 142.35µs | 270.99µs | 5 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 5000 messages, 20-part replies | 1.144ms |  |  | 1.066ms | 2.167ms | 5 |
| external-message-conversion › core: external message reasoning continuations › 100 matches | 38.50µs |  |  | 36.48µs | 78.76µs | 5 |
| external-message-conversion › core: external message reasoning continuations › 1000 matches | 393.29µs |  |  | 371.70µs | 827.56µs | 5 |
| external-message-conversion › core: external message reasoning continuations › 5000 matches | 2.105ms |  |  | 2.002ms | 4.283ms | 5 |
| external-message-conversion › core: external message tool results › 100 matches | 49.89µs |  |  | 46.72µs | 99.24µs | 5 |
| external-message-conversion › core: external message tool results › 1000 matches | 524.08µs |  |  | 480.48µs | 1.030ms | 5 |
| external-message-conversion › core: external message tool results › 5000 matches | 2.675ms |  |  | 2.500ms | 5.340ms | 5 |
| external-message-conversion › core: external message unique tool calls › 100 matches | 23.40µs |  |  | 22.82µs | 48.39µs | 5 |
| external-message-conversion › core: external message unique tool calls › 1000 matches | 223.43µs |  |  | 223.43µs | 474.89µs | 5 |
| external-message-conversion › core: external message unique tool calls › 5000 matches | 1.250ms |  |  | 1.197ms | 2.529ms | 5 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 1 text parts | 0.16µs |  |  | 0.15µs | 0.27µs | 5 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 10 text parts | 0.26µs |  |  | 0.26µs | 0.46µs | 5 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 100 text parts | 1.48µs |  |  | 1.48µs | 2.47µs | 5 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 1 tool calls | 0.44µs |  |  | 0.41µs | 0.74µs | 5 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 10 tool calls | 2.10µs |  |  | 1.98µs | 4.10µs | 5 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 100 tool calls | 18.20µs |  |  | 17.87µs | 38.08µs | 5 |
| interactable-array-patches › core: id-keyed interactable array patches › 1000 items and patches | 95.33µs |  |  | 91.21µs | 143.57µs | 5 |
| interactable-array-patches › core: id-keyed interactable array patches › 5000 items and patches | 476.38µs |  |  | 439.80µs | 838.28µs | 5 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tilde runs on one line | 1.397ms |  |  | 1.349ms | 2.800ms | 5 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tildes after prose | 100.74µs |  |  | 97.78µs | 206.73µs | 5 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 triple-backtick spans on one line | 1.854ms |  |  | 1.764ms | 3.826ms | 5 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 5,000 code spans in one paragraph | 254.44µs |  |  | 224.38µs | 507.67µs | 5 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, mixed message, 100 sections | 358.49µs |  |  | 357.05µs | 713.88µs | 5 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tilde runs on one line | 3.512ms |  |  | 3.512ms | 7.939ms | 5 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tildes after prose | 449.72µs |  |  | 449.05µs | 908.82µs | 5 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 triple-backtick spans on one line | 10.626ms |  |  | 10.626ms | 24.531ms | 5 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 5,000 code spans in one paragraph | 1.829ms |  |  | 1.747ms | 3.764ms | 5 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, mixed message, 100 sections | 1.420ms |  |  | 1.389ms | 2.759ms | 5 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown | 1.614ms |  |  | 1.592ms | 3.110ms | 5 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown deferred | 1.698ms |  |  | 1.671ms | 3.299ms | 5 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown | 11.328ms |  |  | 11.316ms | 21.027ms | 5 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown deferred | 12.642ms |  |  | 12.435ms | 22.046ms | 5 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 1 paragraphs | 933.49µs |  |  | 912.95µs | 1.659ms | 5 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 10 paragraphs | 1.602ms |  |  | 1.549ms | 3.201ms | 5 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 50 paragraphs | 6.113ms |  |  | 5.637ms | 10.108ms | 5 |
| markdown-streaming › react-markdown: the same token with defer on › 1 paragraphs deferred | 1.476ms |  |  | 1.439ms | 1.829ms | 5 |
| markdown-streaming › react-markdown: the same token with defer on › 10 paragraphs deferred | 1.536ms |  |  | 1.521ms | 2.857ms | 5 |
| markdown-streaming › react-markdown: the same token with defer on › 50 paragraphs deferred | 4.015ms |  |  | 3.736ms | 8.574ms | 5 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 1000 character argument in 16-character deltas | 190.87µs |  |  | 181.25µs | 322.55µs | 5 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 10000 character argument in 16-character deltas | 1.624ms |  |  | 1.564ms | 2.625ms | 5 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 500 short object entries in 16-character deltas | 167.109ms |  |  | 159.187ms | 301.722ms | 5 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 50000 character argument in 16-character deltas | 7.880ms |  |  | 7.793ms | 12.137ms | 5 |
| react-pi-message-projection › react-pi: streaming tail projection › 10 stable messages | 1.31µs |  |  | 1.26µs | 2.30µs | 5 |
| react-pi-message-projection › react-pi: streaming tail projection › 1000 stable messages | 6.00µs |  |  | 5.37µs | 8.80µs | 5 |
| react-pi-message-projection › react-pi: streaming tail projection › 5000 stable messages | 18.62µs |  |  | 18.62µs | 36.95µs | 5 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 1 chunks | 4.62µs |  |  | 4.62µs | 6.41µs | 5 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 101 chunks | 14.05µs |  |  | 13.93µs | 20.02µs | 5 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1 chunks | 46.54µs |  |  | 45.56µs | 62.73µs | 5 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1025 chunks | 182.29µs |  |  | 166.07µs | 254.27µs | 5 |
| thread-scaling › external-store thread: mount+unmount by message count › 10 messages | 3.481ms |  |  | 3.481ms | 7.363ms | 5 |
| thread-scaling › external-store thread: mount+unmount by message count › 100 messages | 26.775ms |  |  | 24.893ms | 46.938ms | 5 |
| thread-scaling › external-store thread: mount+unmount by message count › 1000 messages | 369.931ms |  |  | 316.446ms | 493.707ms | 5 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 10 messages | 256.82µs |  |  | 256.82µs | 744.94µs | 5 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 100 messages | 432.26µs |  |  | 432.26µs | 1.107ms | 5 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 1000 messages | 2.367ms |  |  | 2.197ms | 4.398ms | 5 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 10 messages | 259.34µs |  |  | 259.34µs | 685.74µs | 5 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 100 messages | 804.15µs |  |  | 796.36µs | 1.623ms | 5 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 1000 messages | 7.843ms |  |  | 7.843ms | 14.767ms | 5 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 10 messages | 253.56µs |  |  | 253.56µs | 668.29µs | 5 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 100 messages | 564.17µs |  |  | 564.17µs | 1.316ms | 5 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 1000 messages | 5.130ms |  |  | 5.130ms | 9.435ms | 5 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 10 messages | 123.32µs |  |  | 120.47µs | 357.44µs | 5 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 100 messages | 249.78µs |  |  | 249.78µs | 628.60µs | 5 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 1000 messages | 1.675ms |  |  | 1.675ms | 4.015ms | 5 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 10 messages | 12.70µs |  |  | 12.70µs | 40.72µs | 5 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 100 messages | 22.21µs |  |  | 22.21µs | 54.53µs | 5 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 1000 messages | 142.71µs |  |  | 142.71µs | 299.07µs | 5 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 10 messages | 359.99µs |  |  | 359.99µs | 825.55µs | 5 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 100 messages | 646.04µs |  |  | 631.79µs | 1.348ms | 5 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 1000 messages | 5.837ms |  |  | 5.090ms | 8.775ms | 5 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 1000 bytes | 141.97µs |  |  | 141.97µs | 256.08µs | 5 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 10000 bytes | 1.270ms |  |  | 1.270ms | 2.182ms | 5 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 5000 bytes | 645.89µs |  |  | 645.89µs | 1.090ms | 5 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 1000 bytes | 176.47µs |  |  | 169.40µs | 293.39µs | 5 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 10000 bytes | 1.544ms |  |  | 1.509ms | 2.531ms | 5 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 5000 bytes | 796.88µs |  |  | 761.13µs | 1.294ms | 5 |
| tool-args › assistant-stream: complete accumulated arguments (single delta) › 10,000 array elements | 340.40µs |  |  | 189.09µs | 351.68µs | 5 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 array entries | 14.315ms |  |  | 14.315ms | 26.013ms | 5 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 object entries | 395.561ms |  |  | 381.074ms | 658.848ms | 5 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 1000 bytes | 131.28µs |  |  | 123.63µs | 233.25µs | 5 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 10000 bytes | 1.127ms |  |  | 1.044ms | 1.822ms | 5 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 5000 bytes | 576.11µs |  |  | 533.39µs | 932.01µs | 5 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 10000 bytes | 100.40µs |  |  | 100.40µs | 207.88µs | 5 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 50000 bytes | 482.79µs |  |  | 482.79µs | 937.64µs | 5 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 10000 bytes | 108.30µs |  |  | 108.30µs | 220.73µs | 5 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 50000 bytes | 496.61µs |  |  | 496.61µs | 999.24µs | 5 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRoot | 1.907ms |  |  | 1.884ms | 3.613ms | 5 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootDeps | 1.963ms |  |  | 1.911ms | 3.494ms | 5 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootStable | 1.860ms |  |  | 1.823ms | 3.453ms | 5 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › react | 1.832ms |  |  | 1.832ms | 3.851ms | 5 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › tapRoot | 1.164ms |  |  | 1.139ms | 2.132ms | 5 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRoot | 1.772ms |  |  | 1.772ms | 3.297ms | 5 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootDeps | 1.727ms |  |  | 1.697ms | 3.342ms | 5 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootStable | 150.78µs |  |  | 141.81µs | 250.38µs | 5 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › react | 80.91µs |  |  | 78.92µs | 150.62µs | 5 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › tapRoot | 943.09µs |  |  | 925.37µs | 1.677ms | 5 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › deps | 1.372ms |  |  | 1.302ms | 2.408ms | 5 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › no-deps | 1.576ms |  |  | 1.510ms | 3.114ms | 5 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › deps | 37.02µs |  |  | 35.81µs | 68.48µs | 5 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › no-deps | 38.60µs |  |  | 38.60µs | 68.23µs | 5 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › deps | 87.89µs |  |  | 83.51µs | 141.81µs | 5 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › no-deps | 824.28µs |  |  | 824.28µs | 1.559ms | 5 |

informational; points come from different runners of the same class, so read trends, not single deltas.
