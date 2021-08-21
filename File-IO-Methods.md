All examples assume **common-fn-js** has been included as: 

```javascript
const COMMON = require("common-fn-js");
```

<a id="loadFile"></a>

### loadFile :: filename:STRING, encoding:STRING|NULL -> PROMISE(STRING|BUFFER)
Reads file from given filename using given encoding, returning promise of that file. If encoding is NULL,
then file is read as a binary [Buffer](https://nodejs.org/api/buffer.html#buffer_class_buffer) object.

```javascript
COMMON.loadFile("/path/to/text.txt", "utf8").then(text=>{
  console.log(text);  // Write text from loaded file to STDOUT
}).catch(err=>{
  console.error(err); // Writes error to STDERR
})
```
<a id="loadText"></a>

### loadText :: filename:STRING -> PROMISE(STRING)
Loads file as text, returning promise of read text.

```javascript
(async () => {
  try {
    let text = await COMMON.loadText("/path/to/text.txt");
    console.log(text);   // Write text from loaded file to STDOUT
  } catch (err) {
    console.error(err);  // Writes error to STDERR
  }
})();
```

<a id="loadJSON"></a>

### loadJSON :: filename:STRING -> PROMISE(JSON)
Loads file as JSON, returning promise of read JSON.

```javascript
COMMON.loadJSON("/path/to/json.json").then(json=>{
  console.log(json);  // Write JSON from loaded file to STDOUT
}).catch(err=>{
  console.error(err); // Writes error to STDERR
});
```
<a id="writeFile"></a>

### writeFile :: filename:STRING, data:*, encoding:STRING|NULL -> PROMISE(STRING)
Write data to given filename using given encoding, returning a promise of the filename if successful. If encoding
is `NULL`, then file data is written as a binary binary [Buffer](https://nodejs.org/api/buffer.html#buffer_class_buffer) object.

```javascript
(async () => {
  try {
    let filename = await COMMON.writeFile("hello_world.txt", "Hello World!", "utf8")
    console.log(filename);  // Write filename from written file to STDOUT
  } catch (err) {
    console.error(err);     // Writes error to STDERR
  }
})();
```

<a id="writeText"></a>

### writeText :: filename:STRING, data:STRING -> PROMISE(STRING)
Writes text to given filename, returning promise of filename.

```javascript
COMMON.writeText("hello_world.txt", "Hello World!").then(filename=>{
  console.log(filename);  // Writes filename of written text file to STDOUT
}).catch(err=>{
  console.error(err);     // Writes error to STDERR
});
```

<a id="writeJSON"></a>

### writeJSON :: filename:STRING, data:JSON -> PROMISE(STRING)
Writea JSON to given filename, returning promise of filename.

```javascript
COMMON.writeText("data.json", {"a":1}).then(filename=>{
  console.log(filename); // Writes filename of written JSON file to STDOUT
}).catch(err=>{
  console.error(err);    // Writes error to STDERR
});
```
<a id="nameOfFile"></a>

### nameOfFile :: filename:STRING -> PROMISE(STRING)
Returns filename without path or extension.

```javascript
(async () => {
  try {
    let name = await COMMON.nameofFile("/path/to/nameOfThisFile.txt");
    console.log(name);    // Writes "nameOfThisFile" to STDOUT
  } catch (err) {
    console.error(err);   // Writes error to STDERR
  }
})();
```

<a id="fileStats"></a>

### fileStats :: filename:STRING -> PROMISE(fs.Stats)
Returns promise of [file stats](https://nodejs.org/api/fs.html#fs_fs_stat_path_options_callback) for the given filename.

```javascript
COMMON.fileStats("/path/to/test.text").then(stats=>{
  let isDirectory = stats.isDirectory(); // FALSE
  let isFile = stats.isFile();           // TRUE
  let size = state.size;                 // Size of file in bytes
  let createdOn = stats.birthtime;       // Timestamp of when file was created
  let modifiedOn = stats.mtime;          // Timestamp of when file was lmodified
}).catch(err=>{
  console.error(err); // Writes error to STDERR
});
```

<a id="readDir"></a>

### readDir :: dirname:STRING -> PROMISE([STRING])
Returns a promise for an array of paths for the given directory name.

```javascript
(async () => {
  try {
    let dir = await COMMON.nameofFile("/path/to/dir");
    dir.forEach((filename, index) => {
      console.log(`${index}. ${filename}`); // Writes to STDOUT
    })
  } catch (err) {
    console.error(err);   // Writes error to STDERR
  }
})();
```

<a id="listFiles"></a>

### listFiles :: dirname:STRING, extension:STRING|VOID -> PROMISE[STRING]
Returns a promise of an array for every filename in every subdirectory of the given directory name filtered by a file extension. If no file extension is given, then all files are returned.

```javascript
COMMON.listFiles("./test", ".txt").then(files=>{
  return files.map(COMMON.loadText);
}).then(files=>{
  return Promise.all(files);
})
.then(files=>{
  files.forEach(file=>{
    console.log(`${file}\n`);  // Writes output of each loaded file to STDOUT
  })
})
.catch(err=>{
  console.error(err);         // Writes error to STDERR
});
```