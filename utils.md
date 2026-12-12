# Data & Serialization Utilities

JSON and XML parsers, plus text/file IO, are **bundled in core** and included via
`<TrussC.h>` — no addon, no extra dependency. Everything is in namespace `tc`.

Relative paths resolve through `getDataPath()` (the executable's `data/` dir, or
`.app/Contents/Resources/data/` in a macOS bundle) — the same rule as image
loading. A bare filename means "in `data/`". Pass an absolute path to bypass.

> Don't hand-roll a parser. If you're scanning a string for `"key":`, stop — use
> `tc::Json`. This trips people up because these helpers aren't obvious from the
> graphics-heavy API surface.

## JSON — `tcJson.h` (nlohmann/json)

`tc::Json` is an alias for `nlohmann::json`.

```cpp
Json j = loadJson("config.json");          // file  -> Json (getDataPath-resolved)
Json j = parseJson(httpResponseBody);      // string -> Json

float t   = j["main"].value("temp", 0.0f); // typed access with default
bool  has = j.contains("weather") && j["weather"].is_array();
auto  arr = j["weather"];                  // iterate, arr[0]["id"].get<int>() ...

saveJson(j, "out.json", 2);                // indent 2; pass -1 for compact
string s = toJsonString(j, -1);

Json cfg;                                  // checked forms: fill `cfg`, return a LoadResult
if (!loadJson("config.json", cfg)) { /* missing or invalid */ }
```

- `.value(key, default)` returns `default` only when the key is **missing**. If the
  key exists but has the wrong type it **throws** — wrap untrusted/remote JSON in
  `try/catch`.
- On parse failure the one-argument `loadJson`/`parseJson` log an error and return a
  null `Json()`. Guard with `j.is_object()` / `j.is_null()` before use, or use the
  `loadJson(path, out)` / `parseJson(str, out)` overloads, which return a `LoadResult`.
- `saveJson`, `Xml::save` and `saveTextFile` return a `SaveResult` (`ok()`, `message`,
  converts to `bool`): `if (!saveJson(j, "out.json")) logError() << "save failed";`
- `tcJsonReflect.h` bridges `TC_REFLECT` members <-> JSON (read/write reflectors).

## XML — `tcXml.h` (pugixml)

`tc::Xml` wraps `pugi::xml_document` (aliases `XmlNode`, `XmlAttribute`). Load with
`loadXml("settings.xml")` / `parseXml(str)`, save with `xml.save("out.xml")`; nodes
and attributes are plain pugixml (`child()`, `attribute()`, `text()`, `as_float()`,
`append_child()`). See `examples/input_output/jsonXmlExample`.

## Text & files — `tcFile.h`

```cpp
string txt = loadTextFile("notes.txt");    // getDataPath-resolved
saveTextFile("notes.txt", txt);
bool   e   = fileExists("secrets.json");
vector<string> entries = listDirectory("images");   // entry names within the dir
```

Path and filesystem helpers: `getFileName`, `getBaseName`, `getFileExtension`,
`getParentDirectory`, `joinPath`, `getAbsolutePath`, `directoryExists`,
`createDirectory` (creates parents), `removeFile`, `getFileSize`. String helpers:
`toString(value[, precision])`, `toInt`, `toFloat`, `toBool`, `splitString`,
`joinString`, `stringReplace`, `toLower` / `toUpper`.

From v0.9.2, `toString(x)` and `<<` (also `logNotice() << x`) print vectors, colors, `Quaternion` and
`Rect` as `(1, 2)`, scoped enums by name, and `fs::path` as UTF-8 text. `toString(bool)`
gives `true` / `false`; a log stream still prints `1` / `0`. An app's own `operator<<`
for these types now clashes with TrussC's: delete it.

## Path resolution — `getDataPath()`

The single resolver every loader above uses:

- absolute path → returned unchanged
- relative path → executable dir + data root (or the bundle's `Resources/data/`)

So `loadJson("x.json")`, `loadXml("x.xml")`, `loadTextFile("x.txt")` and image
loading all agree: a bare filename lives in `data/`. `setDataPathRoot()` changes the
root; `setDataPathToResources()` points it at a macOS / iOS bundle's `Resources/data/`.
