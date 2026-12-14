## aui-perf nightly record

_1 points · 2026-12-14T20:55:22.506Z to 2026-12-14T20:55:22.506Z · latest runner: AMD EPYC 9V45 96-Core Processor · Node v26.14.0_

| bench | latest | Δ7d | Δ30d | min | max | points |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 chunks from one source stream | 435.25µs |  |  | 435.25µs | 435.25µs | 1 |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 controller.enqueue calls | 710.23µs |  |  | 710.23µs | 710.23µs | 1 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 16 deltas × 250 chars | 34.23µs |  |  | 34.23µs | 34.23µs | 1 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 250 deltas × 16 chars | 356.17µs |  |  | 356.17µs | 356.17µs | 1 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 4000 deltas × 1 char (per-token) | 5.519ms |  |  | 5.519ms | 5.519ms | 1 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 100 deltas | 147.75µs |  |  | 147.75µs | 147.75µs | 1 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 1000 deltas | 1.371ms |  |  | 1.371ms | 1.371ms | 1 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 4000 deltas | 5.461ms |  |  | 5.461ms | 5.461ms | 1 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 100 deltas | 5.28µs |  |  | 5.28µs | 5.28µs | 1 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 1000 deltas | 44.25µs |  |  | 44.25µs | 44.25µs | 1 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 4000 deltas | 170.37µs |  |  | 170.37µs | 170.37µs | 1 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 128 parts, distinct providers (stress) | 52.62µs |  |  | 52.62µs | 52.62µs | 1 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 16 parts, one repeated provider | 26.72µs |  |  | 26.72µs | 26.72µs | 1 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 2 parts, one repeated provider | 31.15µs |  |  | 31.15µs | 31.15µs | 1 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 512 parts, distinct providers (stress) | 169.51µs |  |  | 169.51µs | 169.51µs | 1 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 10 static tools | 41.14µs |  |  | 41.14µs | 41.14µs | 1 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 100 static tools | 446.55µs |  |  | 446.55µs | 446.55µs | 1 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 10 static tools | 5.80µs |  |  | 5.80µs | 5.80µs | 1 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 100 static tools | 47.66µs |  |  | 47.66µs | 47.66µs | 1 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 100 deltas | 370.44µs |  |  | 370.44µs | 370.44µs | 1 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 1000 deltas | 3.358ms |  |  | 3.358ms | 3.358ms | 1 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 4000 deltas | 13.419ms |  |  | 13.419ms | 13.419ms | 1 |
| data-stream › assistant-stream: data stream decode + accumulate, one tool-call start per part › 100 parts | 2.097ms |  |  | 2.097ms | 2.097ms | 1 |
| data-stream › assistant-stream: data stream decode + accumulate, one tool-call start per part › 2000 parts | 68.608ms |  |  | 68.608ms | 68.608ms | 1 |
| data-stream › assistant-stream: data stream decode + accumulate, one tool-call start per part › 500 parts | 11.315ms |  |  | 11.315ms | 11.315ms | 1 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 100 deltas | 171.53µs |  |  | 171.53µs | 171.53µs | 1 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 1000 deltas | 1.637ms |  |  | 1.637ms | 1.637ms | 1 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 4000 deltas | 6.589ms |  |  | 6.589ms | 6.589ms | 1 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 1000 messages, 6-part replies | 142.35µs |  |  | 142.35µs | 142.35µs | 1 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 5000 messages, 20-part replies | 1.066ms |  |  | 1.066ms | 1.066ms | 1 |
| external-message-conversion › core: external message reasoning continuations › 100 matches | 36.48µs |  |  | 36.48µs | 36.48µs | 1 |
| external-message-conversion › core: external message reasoning continuations › 1000 matches | 371.70µs |  |  | 371.70µs | 371.70µs | 1 |
| external-message-conversion › core: external message reasoning continuations › 5000 matches | 2.002ms |  |  | 2.002ms | 2.002ms | 1 |
| external-message-conversion › core: external message tool results › 100 matches | 46.72µs |  |  | 46.72µs | 46.72µs | 1 |
| external-message-conversion › core: external message tool results › 1000 matches | 480.48µs |  |  | 480.48µs | 480.48µs | 1 |
| external-message-conversion › core: external message tool results › 5000 matches | 2.500ms |  |  | 2.500ms | 2.500ms | 1 |
| external-message-conversion › core: external message unique tool calls › 100 matches | 22.82µs |  |  | 22.82µs | 22.82µs | 1 |
| external-message-conversion › core: external message unique tool calls › 1000 matches | 224.20µs |  |  | 224.20µs | 224.20µs | 1 |
| external-message-conversion › core: external message unique tool calls › 5000 matches | 1.197ms |  |  | 1.197ms | 1.197ms | 1 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 1 text parts | 0.15µs |  |  | 0.15µs | 0.15µs | 1 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 10 text parts | 0.26µs |  |  | 0.26µs | 0.26µs | 1 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 100 text parts | 1.49µs |  |  | 1.49µs | 1.49µs | 1 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 1 tool calls | 0.43µs |  |  | 0.43µs | 0.43µs | 1 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 10 tool calls | 1.98µs |  |  | 1.98µs | 1.98µs | 1 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 100 tool calls | 17.87µs |  |  | 17.87µs | 17.87µs | 1 |
| interactable-array-patches › core: id-keyed interactable array patches › 1000 items and patches | 91.21µs |  |  | 91.21µs | 91.21µs | 1 |
| interactable-array-patches › core: id-keyed interactable array patches › 5000 items and patches | 439.80µs |  |  | 439.80µs | 439.80µs | 1 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tilde runs on one line | 1.349ms |  |  | 1.349ms | 1.349ms | 1 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tildes after prose | 97.78µs |  |  | 97.78µs | 97.78µs | 1 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 triple-backtick spans on one line | 1.764ms |  |  | 1.764ms | 1.764ms | 1 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 5,000 code spans in one paragraph | 224.38µs |  |  | 224.38µs | 224.38µs | 1 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, mixed message, 100 sections | 357.05µs |  |  | 357.05µs | 357.05µs | 1 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tilde runs on one line | 3.773ms |  |  | 3.773ms | 3.773ms | 1 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tildes after prose | 449.05µs |  |  | 449.05µs | 449.05µs | 1 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 triple-backtick spans on one line | 10.749ms |  |  | 10.749ms | 10.749ms | 1 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 5,000 code spans in one paragraph | 1.747ms |  |  | 1.747ms | 1.747ms | 1 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, mixed message, 100 sections | 1.389ms |  |  | 1.389ms | 1.389ms | 1 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown | 1.592ms |  |  | 1.592ms | 1.592ms | 1 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown deferred | 1.671ms |  |  | 1.671ms | 1.671ms | 1 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown | 11.316ms |  |  | 11.316ms | 11.316ms | 1 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown deferred | 12.435ms |  |  | 12.435ms | 12.435ms | 1 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 1 paragraphs | 912.95µs |  |  | 912.95µs | 912.95µs | 1 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 10 paragraphs | 1.549ms |  |  | 1.549ms | 1.549ms | 1 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 50 paragraphs | 5.637ms |  |  | 5.637ms | 5.637ms | 1 |
| markdown-streaming › react-markdown: the same token with defer on › 1 paragraphs deferred | 1.466ms |  |  | 1.466ms | 1.466ms | 1 |
| markdown-streaming › react-markdown: the same token with defer on › 10 paragraphs deferred | 1.521ms |  |  | 1.521ms | 1.521ms | 1 |
| markdown-streaming › react-markdown: the same token with defer on › 50 paragraphs deferred | 3.736ms |  |  | 3.736ms | 3.736ms | 1 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 1000 character argument in 16-character deltas | 181.25µs |  |  | 181.25µs | 181.25µs | 1 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 10000 character argument in 16-character deltas | 1.564ms |  |  | 1.564ms | 1.564ms | 1 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 500 short object entries in 16-character deltas | 159.187ms |  |  | 159.187ms | 159.187ms | 1 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 50000 character argument in 16-character deltas | 7.793ms |  |  | 7.793ms | 7.793ms | 1 |
| react-pi-message-projection › react-pi: streaming tail projection › 10 stable messages | 1.27µs |  |  | 1.27µs | 1.27µs | 1 |
| react-pi-message-projection › react-pi: streaming tail projection › 1000 stable messages | 5.91µs |  |  | 5.91µs | 5.91µs | 1 |
| react-pi-message-projection › react-pi: streaming tail projection › 5000 stable messages | 19.20µs |  |  | 19.20µs | 19.20µs | 1 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 1 chunks | 4.68µs |  |  | 4.68µs | 4.68µs | 1 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 101 chunks | 13.93µs |  |  | 13.93µs | 13.93µs | 1 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1 chunks | 45.56µs |  |  | 45.56µs | 45.56µs | 1 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1025 chunks | 166.07µs |  |  | 166.07µs | 166.07µs | 1 |
| thread-scaling › external-store thread: mount+unmount by message count › 10 messages | 4.049ms |  |  | 4.049ms | 4.049ms | 1 |
| thread-scaling › external-store thread: mount+unmount by message count › 100 messages | 27.113ms |  |  | 27.113ms | 27.113ms | 1 |
| thread-scaling › external-store thread: mount+unmount by message count › 1000 messages | 374.812ms |  |  | 374.812ms | 374.812ms | 1 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 10 messages | 261.58µs |  |  | 261.58µs | 261.58µs | 1 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 100 messages | 436.41µs |  |  | 436.41µs | 436.41µs | 1 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 1000 messages | 2.197ms |  |  | 2.197ms | 2.197ms | 1 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 10 messages | 263.91µs |  |  | 263.91µs | 263.91µs | 1 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 100 messages | 796.36µs |  |  | 796.36µs | 796.36µs | 1 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 1000 messages | 11.122ms |  |  | 11.122ms | 11.122ms | 1 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 10 messages | 256.65µs |  |  | 256.65µs | 256.65µs | 1 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 100 messages | 576.41µs |  |  | 576.41µs | 576.41µs | 1 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 1000 messages | 5.199ms |  |  | 5.199ms | 5.199ms | 1 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 10 messages | 120.47µs |  |  | 120.47µs | 120.47µs | 1 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 100 messages | 267.96µs |  |  | 267.96µs | 267.96µs | 1 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 1000 messages | 1.677ms |  |  | 1.677ms | 1.677ms | 1 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 10 messages | 13.36µs |  |  | 13.36µs | 13.36µs | 1 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 100 messages | 22.80µs |  |  | 22.80µs | 22.80µs | 1 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 1000 messages | 143.60µs |  |  | 143.60µs | 143.60µs | 1 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 10 messages | 372.24µs |  |  | 372.24µs | 372.24µs | 1 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 100 messages | 631.79µs |  |  | 631.79µs | 631.79µs | 1 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 1000 messages | 5.090ms |  |  | 5.090ms | 5.090ms | 1 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 1000 bytes | 144.02µs |  |  | 144.02µs | 144.02µs | 1 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 10000 bytes | 1.293ms |  |  | 1.293ms | 1.293ms | 1 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 5000 bytes | 648.77µs |  |  | 648.77µs | 648.77µs | 1 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 1000 bytes | 175.21µs |  |  | 175.21µs | 175.21µs | 1 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 10000 bytes | 1.586ms |  |  | 1.586ms | 1.586ms | 1 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 5000 bytes | 789.51µs |  |  | 789.51µs | 789.51µs | 1 |
| tool-args › assistant-stream: complete accumulated arguments (single delta) › 10,000 array elements | 189.09µs |  |  | 189.09µs | 189.09µs | 1 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 array entries | 14.340ms |  |  | 14.340ms | 14.340ms | 1 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 object entries | 381.074ms |  |  | 381.074ms | 381.074ms | 1 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 1000 bytes | 131.00µs |  |  | 131.00µs | 131.00µs | 1 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 10000 bytes | 1.095ms |  |  | 1.095ms | 1.095ms | 1 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 5000 bytes | 564.61µs |  |  | 564.61µs | 564.61µs | 1 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 10000 bytes | 105.18µs |  |  | 105.18µs | 105.18µs | 1 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 50000 bytes | 484.13µs |  |  | 484.13µs | 484.13µs | 1 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 10000 bytes | 115.02µs |  |  | 115.02µs | 115.02µs | 1 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 50000 bytes | 513.71µs |  |  | 513.71µs | 513.71µs | 1 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRoot | 1.884ms |  |  | 1.884ms | 1.884ms | 1 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootDeps | 1.911ms |  |  | 1.911ms | 1.911ms | 1 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootStable | 1.823ms |  |  | 1.823ms | 1.823ms | 1 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › react | 1.833ms |  |  | 1.833ms | 1.833ms | 1 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › tapRoot | 1.139ms |  |  | 1.139ms | 1.139ms | 1 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRoot | 1.808ms |  |  | 1.808ms | 1.808ms | 1 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootDeps | 1.697ms |  |  | 1.697ms | 1.697ms | 1 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootStable | 141.81µs |  |  | 141.81µs | 141.81µs | 1 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › react | 78.92µs |  |  | 78.92µs | 78.92µs | 1 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › tapRoot | 925.37µs |  |  | 925.37µs | 925.37µs | 1 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › deps | 1.302ms |  |  | 1.302ms | 1.302ms | 1 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › no-deps | 1.510ms |  |  | 1.510ms | 1.510ms | 1 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › deps | 35.81µs |  |  | 35.81µs | 35.81µs | 1 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › no-deps | 38.97µs |  |  | 38.97µs | 38.97µs | 1 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › deps | 83.51µs |  |  | 83.51µs | 83.51µs | 1 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › no-deps | 851.97µs |  |  | 851.97µs | 851.97µs | 1 |

informational; points come from different runners of the same class, so read trends, not single deltas.
