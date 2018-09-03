Pgpmime is an email library that aims to provide a faithful implementation of the PGP/MIME OpenPGP encrypted email standard described in [RFC3156](https://tools.ietf.org/html/rfc3156). Pgpmime is built on top of [OpenPGP.js](https://github.com/openpgpjs/openpgpjs) The aim is to write Pgpmime in [Reason](https://reasonml.github.io/), which compiles to Javascript.

## Draft specification

```Reason
module type Pgpmime = {

  type job;
  type key;

  type optimize : int;
  let speed : optimize;
  let memory : optimize;

  type separator : string;
  type fileref; /* Either File or Blob, see https://developer.mozilla.org/en-US/docs/Web/API/FileReader */
  type stream; /* Based on ReadableStream, see https://developer.mozilla.org/en-US/docs/Web/API/ReadableStream/ReadableStream */

  let create : ( list(key), optimize, separator ) => job;

  let addKeys : (job, list(key) ) => job;
  let enqueue : (job, list(file) ) => job;
  let concat : (job, string, separator ) => job;

  let process : (job) => stream;
  let yield : (job) => string;
}
```