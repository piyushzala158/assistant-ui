## aui-perf nightly record

_2 points · 2026-12-14T20:55:22.506Z to 2026-12-16T00:28:04.068Z · latest runner: Intel(R) Xeon(R) 6975P-C · Node v26.14.0_

| bench | latest | Δ7d | Δ30d | min | max | points |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 chunks from one source stream | 532.31µs |  |  | 435.25µs | 532.31µs | 2 |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 controller.enqueue calls | 821.05µs |  |  | 710.23µs | 821.05µs | 2 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 16 deltas × 250 chars | 34.27µs |  |  | 34.23µs | 34.27µs | 2 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 250 deltas × 16 chars | 362.49µs |  |  | 356.17µs | 362.49µs | 2 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 4000 deltas × 1 char (per-token) | 5.544ms |  |  | 5.519ms | 5.544ms | 2 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 100 deltas | 153.51µs |  |  | 147.75µs | 153.51µs | 2 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 1000 deltas | 1.403ms |  |  | 1.371ms | 1.403ms | 2 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 4000 deltas | 5.517ms |  |  | 5.461ms | 5.517ms | 2 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 100 deltas | 6.13µs |  |  | 5.28µs | 6.13µs | 2 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 1000 deltas | 51.40µs |  |  | 44.25µs | 51.40µs | 2 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 4000 deltas | 202.42µs |  |  | 170.37µs | 202.42µs | 2 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 128 parts, distinct providers (stress) | 62.36µs |  |  | 52.62µs | 62.36µs | 2 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 16 parts, one repeated provider | 33.41µs |  |  | 26.72µs | 33.41µs | 2 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 2 parts, one repeated provider | 35.05µs |  |  | 31.15µs | 35.05µs | 2 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 512 parts, distinct providers (stress) | 199.55µs |  |  | 169.51µs | 199.55µs | 2 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 10 static tools | 48.75µs |  |  | 41.14µs | 48.75µs | 2 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 100 static tools | 471.55µs |  |  | 446.55µs | 471.55µs | 2 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 10 static tools | 6.79µs |  |  | 5.80µs | 6.79µs | 2 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 100 static tools | 52.08µs |  |  | 47.66µs | 52.08µs | 2 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 100 deltas | 421.01µs |  |  | 370.44µs | 421.01µs | 2 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 1000 deltas | 3.524ms |  |  | 3.358ms | 3.524ms | 2 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 4000 deltas | 13.718ms |  |  | 13.419ms | 13.718ms | 2 |
| data-stream › assistant-stream: data stream decode + accumulate, one tool-call start per part › 100 parts | 2.410ms |  |  | 2.097ms | 2.410ms | 2 |
| data-stream › assistant-stream: data stream decode + accumulate, one tool-call start per part › 2000 parts | 61.260ms |  |  | 61.260ms | 68.608ms | 2 |
| data-stream › assistant-stream: data stream decode + accumulate, one tool-call start per part › 500 parts | 12.043ms |  |  | 11.315ms | 12.043ms | 2 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 100 deltas | 170.85µs |  |  | 170.85µs | 171.53µs | 2 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 1000 deltas | 1.612ms |  |  | 1.612ms | 1.637ms | 2 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 4000 deltas | 6.322ms |  |  | 6.322ms | 6.589ms | 2 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 1000 messages, 6-part replies | 190.88µs |  |  | 142.35µs | 190.88µs | 2 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 5000 messages, 20-part replies | 2.001ms |  |  | 1.066ms | 2.001ms | 2 |
| external-message-conversion › core: external message reasoning continuations › 100 matches | 47.24µs |  |  | 36.48µs | 47.24µs | 2 |
| external-message-conversion › core: external message reasoning continuations › 1000 matches | 473.84µs |  |  | 371.70µs | 473.84µs | 2 |
| external-message-conversion › core: external message reasoning continuations › 5000 matches | 2.561ms |  |  | 2.002ms | 2.561ms | 2 |
| external-message-conversion › core: external message tool results › 100 matches | 64.82µs |  |  | 46.72µs | 64.82µs | 2 |
| external-message-conversion › core: external message tool results › 1000 matches | 651.84µs |  |  | 480.48µs | 651.84µs | 2 |
| external-message-conversion › core: external message tool results › 5000 matches | 3.533ms |  |  | 2.500ms | 3.533ms | 2 |
| external-message-conversion › core: external message unique tool calls › 100 matches | 30.45µs |  |  | 22.82µs | 30.45µs | 2 |
| external-message-conversion › core: external message unique tool calls › 1000 matches | 292.79µs |  |  | 224.20µs | 292.79µs | 2 |
| external-message-conversion › core: external message unique tool calls › 5000 matches | 1.586ms |  |  | 1.197ms | 1.586ms | 2 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 1 text parts | 0.17µs |  |  | 0.15µs | 0.17µs | 2 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 10 text parts | 0.31µs |  |  | 0.26µs | 0.31µs | 2 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 100 text parts | 1.57µs |  |  | 1.49µs | 1.57µs | 2 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 1 tool calls | 0.41µs |  |  | 0.41µs | 0.43µs | 2 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 10 tool calls | 2.58µs |  |  | 1.98µs | 2.58µs | 2 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 100 tool calls | 23.62µs |  |  | 17.87µs | 23.62µs | 2 |
| interactable-array-patches › core: id-keyed interactable array patches › 1000 items and patches | 111.86µs |  |  | 91.21µs | 111.86µs | 2 |
| interactable-array-patches › core: id-keyed interactable array patches › 5000 items and patches | 647.90µs |  |  | 439.80µs | 647.90µs | 2 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tilde runs on one line | 1.939ms |  |  | 1.349ms | 1.939ms | 2 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tildes after prose | 118.40µs |  |  | 97.78µs | 118.40µs | 2 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 triple-backtick spans on one line | 2.535ms |  |  | 1.764ms | 2.535ms | 2 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 5,000 code spans in one paragraph | 344.36µs |  |  | 224.38µs | 344.36µs | 2 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, mixed message, 100 sections | 511.59µs |  |  | 357.05µs | 511.59µs | 2 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tilde runs on one line | 5.802ms |  |  | 3.773ms | 5.802ms | 2 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tildes after prose | 479.41µs |  |  | 449.05µs | 479.41µs | 2 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 triple-backtick spans on one line | 14.506ms |  |  | 10.749ms | 14.506ms | 2 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 5,000 code spans in one paragraph | 2.339ms |  |  | 1.747ms | 2.339ms | 2 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, mixed message, 100 sections | 1.799ms |  |  | 1.389ms | 1.799ms | 2 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown | 2.057ms |  |  | 1.592ms | 2.057ms | 2 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown deferred | 2.258ms |  |  | 1.671ms | 2.258ms | 2 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown | 13.507ms |  |  | 11.316ms | 13.507ms | 2 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown deferred | 14.588ms |  |  | 12.435ms | 14.588ms | 2 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 1 paragraphs | 1.209ms |  |  | 912.95µs | 1.209ms | 2 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 10 paragraphs | 2.028ms |  |  | 1.549ms | 2.028ms | 2 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 50 paragraphs | 6.988ms |  |  | 5.637ms | 6.988ms | 2 |
| markdown-streaming › react-markdown: the same token with defer on › 1 paragraphs deferred | 1.591ms |  |  | 1.466ms | 1.591ms | 2 |
| markdown-streaming › react-markdown: the same token with defer on › 10 paragraphs deferred | 1.996ms |  |  | 1.521ms | 1.996ms | 2 |
| markdown-streaming › react-markdown: the same token with defer on › 50 paragraphs deferred | 6.128ms |  |  | 3.736ms | 6.128ms | 2 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 1000 character argument in 16-character deltas | 198.53µs |  |  | 181.25µs | 198.53µs | 2 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 10000 character argument in 16-character deltas | 1.695ms |  |  | 1.564ms | 1.695ms | 2 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 500 short object entries in 16-character deltas | 186.408ms |  |  | 159.187ms | 186.408ms | 2 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 50000 character argument in 16-character deltas | 7.952ms |  |  | 7.793ms | 7.952ms | 2 |
| react-pi-message-projection › react-pi: streaming tail projection › 10 stable messages | 1.27µs |  |  | 1.27µs | 1.27µs | 2 |
| react-pi-message-projection › react-pi: streaming tail projection › 1000 stable messages | 5.37µs |  |  | 5.37µs | 5.91µs | 2 |
| react-pi-message-projection › react-pi: streaming tail projection › 5000 stable messages | 25.56µs |  |  | 19.20µs | 25.56µs | 2 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 1 chunks | 4.71µs |  |  | 4.68µs | 4.71µs | 2 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 101 chunks | 15.44µs |  |  | 13.93µs | 15.44µs | 2 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1 chunks | 45.69µs |  |  | 45.56µs | 45.69µs | 2 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1025 chunks | 180.77µs |  |  | 166.07µs | 180.77µs | 2 |
| thread-scaling › external-store thread: mount+unmount by message count › 10 messages | 4.512ms |  |  | 4.049ms | 4.512ms | 2 |
| thread-scaling › external-store thread: mount+unmount by message count › 100 messages | 25.548ms |  |  | 25.548ms | 27.113ms | 2 |
| thread-scaling › external-store thread: mount+unmount by message count › 1000 messages | 327.732ms |  |  | 327.732ms | 374.812ms | 2 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 10 messages | 374.08µs |  |  | 261.58µs | 374.08µs | 2 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 100 messages | 687.77µs |  |  | 436.41µs | 687.77µs | 2 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 1000 messages | 3.312ms |  |  | 2.197ms | 3.312ms | 2 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 10 messages | 368.93µs |  |  | 263.91µs | 368.93µs | 2 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 100 messages | 1.277ms |  |  | 796.36µs | 1.277ms | 2 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 1000 messages | 9.109ms |  |  | 9.109ms | 11.122ms | 2 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 10 messages | 356.98µs |  |  | 256.65µs | 356.98µs | 2 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 100 messages | 985.51µs |  |  | 576.41µs | 985.51µs | 2 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 1000 messages | 6.515ms |  |  | 5.199ms | 6.515ms | 2 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 10 messages | 148.89µs |  |  | 120.47µs | 148.89µs | 2 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 100 messages | 389.46µs |  |  | 267.96µs | 389.46µs | 2 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 1000 messages | 2.532ms |  |  | 1.677ms | 2.532ms | 2 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 10 messages | 15.33µs |  |  | 13.36µs | 15.33µs | 2 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 100 messages | 26.73µs |  |  | 22.80µs | 26.73µs | 2 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 1000 messages | 199.73µs |  |  | 143.60µs | 199.73µs | 2 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 10 messages | 509.83µs |  |  | 372.24µs | 509.83µs | 2 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 100 messages | 1.043ms |  |  | 631.79µs | 1.043ms | 2 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 1000 messages | 6.268ms |  |  | 5.090ms | 6.268ms | 2 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 1000 bytes | 154.48µs |  |  | 144.02µs | 154.48µs | 2 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 10000 bytes | 1.438ms |  |  | 1.293ms | 1.438ms | 2 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 5000 bytes | 715.71µs |  |  | 648.77µs | 715.71µs | 2 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 1000 bytes | 176.80µs |  |  | 175.21µs | 176.80µs | 2 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 10000 bytes | 1.509ms |  |  | 1.509ms | 1.586ms | 2 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 5000 bytes | 761.13µs |  |  | 761.13µs | 789.51µs | 2 |
| tool-args › assistant-stream: complete accumulated arguments (single delta) › 10,000 array elements | 235.48µs |  |  | 189.09µs | 235.48µs | 2 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 array entries | 16.507ms |  |  | 14.340ms | 16.507ms | 2 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 object entries | 647.731ms |  |  | 381.074ms | 647.731ms | 2 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 1000 bytes | 124.95µs |  |  | 124.95µs | 131.00µs | 2 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 10000 bytes | 1.044ms |  |  | 1.044ms | 1.095ms | 2 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 5000 bytes | 537.13µs |  |  | 537.13µs | 564.61µs | 2 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 10000 bytes | 148.52µs |  |  | 105.18µs | 148.52µs | 2 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 50000 bytes | 687.91µs |  |  | 484.13µs | 687.91µs | 2 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 10000 bytes | 153.78µs |  |  | 115.02µs | 153.78µs | 2 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 50000 bytes | 724.92µs |  |  | 513.71µs | 724.92µs | 2 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRoot | 2.191ms |  |  | 1.884ms | 2.191ms | 2 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootDeps | 2.217ms |  |  | 1.911ms | 2.217ms | 2 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootStable | 2.167ms |  |  | 1.823ms | 2.167ms | 2 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › react | 2.115ms |  |  | 1.833ms | 2.115ms | 2 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › tapRoot | 1.370ms |  |  | 1.139ms | 1.370ms | 2 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRoot | 2.089ms |  |  | 1.808ms | 2.089ms | 2 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootDeps | 2.036ms |  |  | 1.697ms | 2.036ms | 2 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootStable | 159.88µs |  |  | 141.81µs | 159.88µs | 2 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › react | 91.99µs |  |  | 78.92µs | 91.99µs | 2 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › tapRoot | 1.101ms |  |  | 925.37µs | 1.101ms | 2 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › deps | 1.652ms |  |  | 1.302ms | 1.652ms | 2 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › no-deps | 1.922ms |  |  | 1.510ms | 1.922ms | 2 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › deps | 40.72µs |  |  | 35.81µs | 40.72µs | 2 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › no-deps | 41.92µs |  |  | 38.97µs | 41.92µs | 2 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › deps | 102.01µs |  |  | 83.51µs | 102.01µs | 2 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › no-deps | 997.45µs |  |  | 851.97µs | 997.45µs | 2 |

informational; points come from different runners of the same class, so read trends, not single deltas.
