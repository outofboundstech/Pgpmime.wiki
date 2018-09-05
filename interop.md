```Reason
/*See https://developer.mozilla.org/en-US/docs/Web/API/FileReader */

type _filereader; /* Abstract type for a FileReader object */


[@bs.new] external filereader : unit => _filereader = "FileReader";
```