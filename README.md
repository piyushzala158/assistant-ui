## aui-perf nightly record

_3 points · 2026-12-14T20:55:22.506Z to 2026-12-16T15:31:40.222Z · latest runner: AMD EPYC 7763 64-Core Processor · Node v26.14.0_

| bench | latest | Δ7d | Δ30d | min | max | points |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 chunks from one source stream | 834.30µs |  |  | 435.25µs | 834.30µs | 3 |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 controller.enqueue calls | 1.253ms |  |  | 710.23µs | 1.253ms | 3 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 16 deltas × 250 chars | 55.69µs |  |  | 34.23µs | 55.69µs | 3 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 250 deltas × 16 chars | 617.90µs |  |  | 356.17µs | 617.90µs | 3 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 4000 deltas × 1 char (per-token) | 9.492ms |  |  | 5.519ms | 9.492ms | 3 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 100 deltas | 272.59µs |  |  | 147.75µs | 272.59µs | 3 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 1000 deltas | 2.383ms |  |  | 1.371ms | 2.383ms | 3 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 4000 deltas | 9.403ms |  |  | 5.461ms | 9.403ms | 3 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 100 deltas | 9.50µs |  |  | 5.28µs | 9.50µs | 3 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 1000 deltas | 84.58µs |  |  | 44.25µs | 84.58µs | 3 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 4000 deltas | 336.60µs |  |  | 170.37µs | 336.60µs | 3 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 128 parts, distinct providers (stress) | 139.22µs |  |  | 52.62µs | 139.22µs | 3 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 16 parts, one repeated provider | 93.51µs |  |  | 26.72µs | 93.51µs | 3 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 2 parts, one repeated provider | 92.10µs |  |  | 31.15µs | 92.10µs | 3 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 512 parts, distinct providers (stress) | 353.51µs |  |  | 169.51µs | 353.51µs | 3 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 10 static tools | 72.06µs |  |  | 41.14µs | 72.06µs | 3 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 100 static tools | 768.53µs |  |  | 446.55µs | 768.53µs | 3 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 10 static tools | 10.55µs |  |  | 5.80µs | 10.55µs | 3 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 100 static tools | 85.26µs |  |  | 47.66µs | 85.26µs | 3 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 100 deltas | 742.07µs |  |  | 370.44µs | 742.07µs | 3 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 1000 deltas | 5.855ms |  |  | 3.358ms | 5.855ms | 3 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 4000 deltas | 23.178ms |  |  | 13.419ms | 23.178ms | 3 |
| data-stream › assistant-stream: data stream decode + accumulate, one tool-call start per part › 100 parts | 3.775ms |  |  | 2.097ms | 3.775ms | 3 |
| data-stream › assistant-stream: data stream decode + accumulate, one tool-call start per part › 2000 parts | 102.121ms |  |  | 61.260ms | 102.121ms | 3 |
| data-stream › assistant-stream: data stream decode + accumulate, one tool-call start per part › 500 parts | 17.464ms |  |  | 11.315ms | 17.464ms | 3 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 100 deltas | 304.20µs |  |  | 170.85µs | 304.20µs | 3 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 1000 deltas | 2.881ms |  |  | 1.612ms | 2.881ms | 3 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 4000 deltas | 11.378ms |  |  | 6.322ms | 11.378ms | 3 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 1000 messages, 6-part replies | 270.99µs |  |  | 142.35µs | 270.99µs | 3 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 5000 messages, 20-part replies | 2.167ms |  |  | 1.066ms | 2.167ms | 3 |
| external-message-conversion › core: external message reasoning continuations › 100 matches | 78.76µs |  |  | 36.48µs | 78.76µs | 3 |
| external-message-conversion › core: external message reasoning continuations › 1000 matches | 827.56µs |  |  | 371.70µs | 827.56µs | 3 |
| external-message-conversion › core: external message reasoning continuations › 5000 matches | 4.283ms |  |  | 2.002ms | 4.283ms | 3 |
| external-message-conversion › core: external message tool results › 100 matches | 99.24µs |  |  | 46.72µs | 99.24µs | 3 |
| external-message-conversion › core: external message tool results › 1000 matches | 1.030ms |  |  | 480.48µs | 1.030ms | 3 |
| external-message-conversion › core: external message tool results › 5000 matches | 5.340ms |  |  | 2.500ms | 5.340ms | 3 |
| external-message-conversion › core: external message unique tool calls › 100 matches | 48.39µs |  |  | 22.82µs | 48.39µs | 3 |
| external-message-conversion › core: external message unique tool calls › 1000 matches | 474.89µs |  |  | 224.20µs | 474.89µs | 3 |
| external-message-conversion › core: external message unique tool calls › 5000 matches | 2.529ms |  |  | 1.197ms | 2.529ms | 3 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 1 text parts | 0.27µs |  |  | 0.15µs | 0.27µs | 3 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 10 text parts | 0.46µs |  |  | 0.26µs | 0.46µs | 3 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 100 text parts | 2.47µs |  |  | 1.49µs | 2.47µs | 3 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 1 tool calls | 0.74µs |  |  | 0.41µs | 0.74µs | 3 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 10 tool calls | 4.10µs |  |  | 1.98µs | 4.10µs | 3 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 100 tool calls | 38.08µs |  |  | 17.87µs | 38.08µs | 3 |
| interactable-array-patches › core: id-keyed interactable array patches › 1000 items and patches | 143.57µs |  |  | 91.21µs | 143.57µs | 3 |
| interactable-array-patches › core: id-keyed interactable array patches › 5000 items and patches | 838.28µs |  |  | 439.80µs | 838.28µs | 3 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tilde runs on one line | 2.800ms |  |  | 1.349ms | 2.800ms | 3 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tildes after prose | 206.73µs |  |  | 97.78µs | 206.73µs | 3 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 triple-backtick spans on one line | 3.826ms |  |  | 1.764ms | 3.826ms | 3 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 5,000 code spans in one paragraph | 507.67µs |  |  | 224.38µs | 507.67µs | 3 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, mixed message, 100 sections | 713.88µs |  |  | 357.05µs | 713.88µs | 3 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tilde runs on one line | 7.939ms |  |  | 3.773ms | 7.939ms | 3 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tildes after prose | 908.82µs |  |  | 449.05µs | 908.82µs | 3 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 triple-backtick spans on one line | 24.531ms |  |  | 10.749ms | 24.531ms | 3 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 5,000 code spans in one paragraph | 3.764ms |  |  | 1.747ms | 3.764ms | 3 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, mixed message, 100 sections | 2.759ms |  |  | 1.389ms | 2.759ms | 3 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown | 3.110ms |  |  | 1.592ms | 3.110ms | 3 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown deferred | 3.299ms |  |  | 1.671ms | 3.299ms | 3 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown | 21.027ms |  |  | 11.316ms | 21.027ms | 3 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown deferred | 22.046ms |  |  | 12.435ms | 22.046ms | 3 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 1 paragraphs | 1.659ms |  |  | 912.95µs | 1.659ms | 3 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 10 paragraphs | 3.201ms |  |  | 1.549ms | 3.201ms | 3 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 50 paragraphs | 10.108ms |  |  | 5.637ms | 10.108ms | 3 |
| markdown-streaming › react-markdown: the same token with defer on › 1 paragraphs deferred | 1.829ms |  |  | 1.466ms | 1.829ms | 3 |
| markdown-streaming › react-markdown: the same token with defer on › 10 paragraphs deferred | 2.857ms |  |  | 1.521ms | 2.857ms | 3 |
| markdown-streaming › react-markdown: the same token with defer on › 50 paragraphs deferred | 8.574ms |  |  | 3.736ms | 8.574ms | 3 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 1000 character argument in 16-character deltas | 322.55µs |  |  | 181.25µs | 322.55µs | 3 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 10000 character argument in 16-character deltas | 2.625ms |  |  | 1.564ms | 2.625ms | 3 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 500 short object entries in 16-character deltas | 301.722ms |  |  | 159.187ms | 301.722ms | 3 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 50000 character argument in 16-character deltas | 12.137ms |  |  | 7.793ms | 12.137ms | 3 |
| react-pi-message-projection › react-pi: streaming tail projection › 10 stable messages | 2.30µs |  |  | 1.27µs | 2.30µs | 3 |
| react-pi-message-projection › react-pi: streaming tail projection › 1000 stable messages | 8.80µs |  |  | 5.37µs | 8.80µs | 3 |
| react-pi-message-projection › react-pi: streaming tail projection › 5000 stable messages | 36.95µs |  |  | 19.20µs | 36.95µs | 3 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 1 chunks | 6.41µs |  |  | 4.68µs | 6.41µs | 3 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 101 chunks | 20.02µs |  |  | 13.93µs | 20.02µs | 3 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1 chunks | 62.73µs |  |  | 45.56µs | 62.73µs | 3 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1025 chunks | 254.27µs |  |  | 166.07µs | 254.27µs | 3 |
| thread-scaling › external-store thread: mount+unmount by message count › 10 messages | 7.363ms |  |  | 4.049ms | 7.363ms | 3 |
| thread-scaling › external-store thread: mount+unmount by message count › 100 messages | 46.938ms |  |  | 25.548ms | 46.938ms | 3 |
| thread-scaling › external-store thread: mount+unmount by message count › 1000 messages | 493.707ms |  |  | 327.732ms | 493.707ms | 3 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 10 messages | 744.94µs |  |  | 261.58µs | 744.94µs | 3 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 100 messages | 1.107ms |  |  | 436.41µs | 1.107ms | 3 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 1000 messages | 4.398ms |  |  | 2.197ms | 4.398ms | 3 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 10 messages | 685.74µs |  |  | 263.91µs | 685.74µs | 3 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 100 messages | 1.623ms |  |  | 796.36µs | 1.623ms | 3 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 1000 messages | 14.767ms |  |  | 9.109ms | 14.767ms | 3 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 10 messages | 668.29µs |  |  | 256.65µs | 668.29µs | 3 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 100 messages | 1.316ms |  |  | 576.41µs | 1.316ms | 3 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 1000 messages | 9.435ms |  |  | 5.199ms | 9.435ms | 3 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 10 messages | 357.44µs |  |  | 120.47µs | 357.44µs | 3 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 100 messages | 628.60µs |  |  | 267.96µs | 628.60µs | 3 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 1000 messages | 4.015ms |  |  | 1.677ms | 4.015ms | 3 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 10 messages | 40.72µs |  |  | 13.36µs | 40.72µs | 3 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 100 messages | 54.53µs |  |  | 22.80µs | 54.53µs | 3 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 1000 messages | 299.07µs |  |  | 143.60µs | 299.07µs | 3 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 10 messages | 825.55µs |  |  | 372.24µs | 825.55µs | 3 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 100 messages | 1.348ms |  |  | 631.79µs | 1.348ms | 3 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 1000 messages | 8.775ms |  |  | 5.090ms | 8.775ms | 3 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 1000 bytes | 256.08µs |  |  | 144.02µs | 256.08µs | 3 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 10000 bytes | 2.182ms |  |  | 1.293ms | 2.182ms | 3 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 5000 bytes | 1.090ms |  |  | 648.77µs | 1.090ms | 3 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 1000 bytes | 293.39µs |  |  | 175.21µs | 293.39µs | 3 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 10000 bytes | 2.531ms |  |  | 1.509ms | 2.531ms | 3 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 5000 bytes | 1.294ms |  |  | 761.13µs | 1.294ms | 3 |
| tool-args › assistant-stream: complete accumulated arguments (single delta) › 10,000 array elements | 351.68µs |  |  | 189.09µs | 351.68µs | 3 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 array entries | 26.013ms |  |  | 14.340ms | 26.013ms | 3 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 object entries | 658.848ms |  |  | 381.074ms | 658.848ms | 3 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 1000 bytes | 233.25µs |  |  | 124.95µs | 233.25µs | 3 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 10000 bytes | 1.822ms |  |  | 1.044ms | 1.822ms | 3 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 5000 bytes | 932.01µs |  |  | 537.13µs | 932.01µs | 3 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 10000 bytes | 207.88µs |  |  | 105.18µs | 207.88µs | 3 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 50000 bytes | 937.64µs |  |  | 484.13µs | 937.64µs | 3 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 10000 bytes | 220.73µs |  |  | 115.02µs | 220.73µs | 3 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 50000 bytes | 999.24µs |  |  | 513.71µs | 999.24µs | 3 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRoot | 3.613ms |  |  | 1.884ms | 3.613ms | 3 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootDeps | 3.494ms |  |  | 1.911ms | 3.494ms | 3 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootStable | 3.453ms |  |  | 1.823ms | 3.453ms | 3 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › react | 3.851ms |  |  | 1.833ms | 3.851ms | 3 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › tapRoot | 2.132ms |  |  | 1.139ms | 2.132ms | 3 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRoot | 3.297ms |  |  | 1.808ms | 3.297ms | 3 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootDeps | 3.342ms |  |  | 1.697ms | 3.342ms | 3 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootStable | 250.38µs |  |  | 141.81µs | 250.38µs | 3 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › react | 150.62µs |  |  | 78.92µs | 150.62µs | 3 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › tapRoot | 1.677ms |  |  | 925.37µs | 1.677ms | 3 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › deps | 2.408ms |  |  | 1.302ms | 2.408ms | 3 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › no-deps | 3.114ms |  |  | 1.510ms | 3.114ms | 3 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › deps | 68.48µs |  |  | 35.81µs | 68.48µs | 3 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › no-deps | 68.23µs |  |  | 38.97µs | 68.23µs | 3 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › deps | 141.81µs |  |  | 83.51µs | 141.81µs | 3 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › no-deps | 1.559ms |  |  | 851.97µs | 1.559ms | 3 |

informational; points come from different runners of the same class, so read trends, not single deltas.
