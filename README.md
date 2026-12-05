# Teleprinter

The missing Android keyboard API

[![Build](https://github.com/Commit451/Teleprinter/actions/workflows/ci.yml/badge.svg)](https://github.com/Commit451/Teleprinter/actions/workflows/ci.yml)
[![Maven Central](https://img.shields.io/maven-central/v/com.commit451/teleprinter.svg?label=Maven%20Central)](https://central.sonatype.com/artifact/com.commit451/teleprinter)

## Dependency

Add `mavenCentral()` to your dependency repositories, then use the latest published version:

```kotlin
dependencies {
    implementation("com.commit451:teleprinter:3.0.1")
}
```

## Usage
```kotlin
//this == AppCompatActivity
val teleprinter = Teleprinter(this)
teleprinter.showKeyboard(edittext)
//later...
teleprinter.hideKeyboard()
//alternatively...
teleprinter.toggleKeyboard()
```
You can add listeners too:
```kotlin
teleprinter.addOnKeyboardOpenedListener {
    Toast.makeText(this, "Keyboard opened", Toast.LENGTH_SHORT)
            .show()
}
```
and
```kotlin
teleprinter.addOnKeyboardClosedListener {
    Toast.makeText(this, "Keyboard closed", Toast.LENGTH_SHORT)
            .show()
}
```

## Note
It is worth noting that this library is a "hack" around a lack of an official keyboard API from Google,
therefore it is potentially breakable with each Android version, and does not work with certain keyboard
configurations, such as "floating keyboards" or very small keyboards, or even hardware keyboards. Keep
these things in mind when using this library.

License
--------

    Copyright 2019 Commit 451

    Licensed under the Apache License, Version 2.0 (the "License");
    you may not use this file except in compliance with the License.
    You may obtain a copy of the License at

       http://www.apache.org/licenses/LICENSE-2.0

    Unless required by applicable law or agreed to in writing, software
    distributed under the License is distributed on an "AS IS" BASIS,
    WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
    See the License for the specific language governing permissions and
    limitations under the License.
