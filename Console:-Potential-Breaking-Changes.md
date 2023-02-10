## Unshipped, Uningested into Windows

- Pull Request 14735 changes the behavior of `ENABLE_VIRTUAL_TERMINAL_PROCESSING` with regards to multiple screen buffers. Specifically, people who were enabling VT processing on the new buffer and then expecting it to stay enabled on the other buffer will observe that it is _not_ enabled.
    - **Introduced In**: #14735
    - **Ingested In**: NONE YET
    - **First Insider Release**: NONE YET
    - **Servicing Candidate**: No