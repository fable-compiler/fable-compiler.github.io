---
layout: fable-blog-page
title: "Decode missing, null and numeric API fields in Fable"
author: Zhang Bo
date: 2026-12-07
author_link: https://github.com/Mr-ZhangBo
author_image: /static/img/authors/zhang-bo.png
abstract: |
    Turn a JavaScript JSON value into an F# patch command without confusing an omitted field, an explicit null and a duration of zero.
---

A small media catalog lets an editor update the duration that appears in a review queue. Its JSON patch has three meanings. Leave `durationSeconds` out to preserve the current value, send `null` to clear it, or send a number to replace it. Zero is a real value in the catalog.

Fable compiles the decoder to JavaScript, so ordinary JSON rules apply at the boundary. Reading a missing property returns `undefined`. Reading an explicit `null` returns `null`. A truthiness check loses both distinctions and also treats zero as absent. Check whether the JSON object owns the field before reading its value.

## Convert the JSON field into an F# command

Keep the dynamic operations at the boundary. The decoder returns `Keep`, `Clear` or `SetSeconds` to the rest of the application. A malformed message, an unexpected root value and an invalid duration each produce a separate error.

Save the example as `Program.fs`.

```fsharp
module Program

open Fable.Core
open Fable.Core.JsInterop

type DurationPatch =
    | Keep
    | Clear
    | SetSeconds of int

type DecodeError =
    | InvalidJson
    | ExpectedObject
    | InvalidDuration

[<Emit("JSON.parse($0)")>]
let parseJson (_: string): obj = jsNative

[<Emit("$0 !== null && typeof $0 === 'object' && !Array.isArray($0)")>]
let isJsonObject (_: obj): bool = jsNative

[<Emit("Object.prototype.hasOwnProperty.call($0, 'durationSeconds')")>]
let hasDuration (_: obj): bool = jsNative

[<Emit("$0.durationSeconds")>]
let readDuration (_: obj): obj = jsNative

[<Emit("$0 === null")>]
let isExplicitNull (_: obj): bool = jsNative

[<Emit("Number.isInteger($0) && $0 >= 0 && $0 <= 2147483647")>]
let isNonNegativeInt32 (_: obj): bool = jsNative

let decodeDurationPatch (json: string): Result<DurationPatch, DecodeError> =
    let parsed =
        try Ok (parseJson json)
        with _ -> Error InvalidJson

    match parsed with
    | Error error -> Error error
    | Ok value when not (isJsonObject value) -> Error ExpectedObject
    | Ok value when not (hasDuration value) -> Ok Keep
    | Ok value ->
        let duration = readDuration value

        if isExplicitNull duration then Ok Clear
        elif isNonNegativeInt32 duration then Ok (SetSeconds (unbox<int> duration))
        else Error InvalidDuration

let cases = [
    "omitted", "{}", Ok Keep
    "explicit null", """{"durationSeconds":null}""", Ok Clear
    "zero", """{"durationSeconds":0}""", Ok (SetSeconds 0)
    "positive integer", """{"durationSeconds":18}""", Ok (SetSeconds 18)
    "maximum int", """{"durationSeconds":2147483647}""", Ok (SetSeconds 2147483647)
    "numeric string", """{"durationSeconds":"18"}""", Error InvalidDuration
    "boolean", """{"durationSeconds":true}""", Error InvalidDuration
    "fraction", """{"durationSeconds":1.5}""", Error InvalidDuration
    "negative", """{"durationSeconds":-1}""", Error InvalidDuration
    "overflow", """{"durationSeconds":2147483648}""", Error InvalidDuration
    "array root", "[]", Error ExpectedObject
    "null root", "null", Error ExpectedObject
    "invalid JSON", "{", Error InvalidJson
]

for label, input, expected in cases do
    let actual = decodeDurationPatch input

    if actual <> expected then
        failwithf "%s: expected %A, got %A" label expected actual

printfn "%d decoder cases passed." cases.Length
```

The integer check runs before `unbox<int>`. In generated JavaScript, assigning an F# type to a value does not validate the JSON value received at runtime. The JavaScript check accepts integers from zero through the largest signed 32-bit integer. A string, boolean, fraction, negative number or out-of-range integer fails even if a UI might find a way to display it.

## Compile and run the fixture

Save this as `MetadataPatch.fsproj` in the same directory.

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <TargetFramework>net8.0</TargetFramework>
  </PropertyGroup>
  <ItemGroup>
    <Compile Include="Program.fs" />
  </ItemGroup>
</Project>
```

In a new fixture directory, create a `package.json` with `"type": "module"` so Node treats the generated files as ES modules.

```sh
printf '%s\n' '{"type":"module"}' > package.json
npx --yes --package=@fable-org/fable-compiler-js@4.6.0 fable MetadataPatch.fsproj out
node out/Program.js
```

The generated JavaScript prints `13 decoder cases passed.` If you replace the property-ownership check with a truthiness check, at least one of the omitted, explicit null and zero cases will fail.

Your update code can now match on the three F# cases. It can skip writing for `Keep`, clear the stored field for `Clear`, or write the validated value for `SetSeconds`. The wire format stays at the boundary and the rest of the application has a typed decision to work with.

This is the catalog's own normalized patch format. If an upstream metadata adapter supplies the values being edited, map its response into your application model before decoding update requests. The [EasyDown API documentation](https://easydown.org/docs/en/api) shows one example of that upstream boundary. I develop EasyDown, a paid API for supported public media posts. The fixture runs without network requests or credentials after the compiler package is installed.
