# Subsystem traces  /  caw-oss

## Fetch page content by slug

The server normalizes the requested slug before looking up the matching content record.

[Source at line 18](https://github.com/jumpstartscaling/caw-oss/blob/c051c7b0b823c6dd6ef250b14c32c0263caf0063/server/db.js#L18-L18) · [Machine evidence](https://github.com/jumpstartscaling/caw-oss/blob/c051c7b0b823c6dd6ef250b14c32c0263caf0063/server/db.js#L21) · [Explanation basis](https://github.com/jumpstartscaling/caw-oss/blob/c051c7b0b823c6dd6ef250b14c32c0263caf0063/server/db.js#L24)

The slug query selects page metadata and content blocks from caw_content.

The source establishes a candidate operation. Its running consumer and revision have not been verified.

