# File System (FS)

## In practice

A nightly reporting job can read configuration from disk, generate its report, and write the result with `node:fs/promises`. Awaiting the write before publishing the download path keeps users from being sent to a file that is still being generated.
