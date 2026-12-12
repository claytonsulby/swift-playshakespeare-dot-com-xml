# swift-playshakespeare-dot-com-xml

A fork of [severdia/PlayShakespeare.com-XML](https://github.com/severdia/PlayShakespeare.com-XML), the PlayShakespeare.com XML editions of Shakespeare's complete works, turned into a Swift package. The XML files ship as package resources and decode into Swift structs with XMLCoder, so an iOS app can load a play or poem directly.

Active: 2023 to 2026 for the Swift package work. The upstream XML history goes back to 2012.

## What's here

| Path | What it is |
| --- | --- |
| `Package.swift` | `PlayShakespearePackage` library for iOS 14 and later, using XMLCoder and SwiftyXMLParser |
| `Sources/PlayShakespearePackage/PlayShakespearePackage.swift` | Loads a play by `PSPath` and decodes it into `PSPlay` |
| `Sources/PlayShakespearePackage/Model/` | `PSPlay`, `Poem`, `Frontmatter` and the `PSPath` list of works |
| `Sources/PlayShakespearePackage/Resources/` | The XML editions: `playshakespeare_editions`, `first_folio_editions` (with images) and `apocrypha` |
| `Tests/PlayShakespearePackageTests/` | Tests that walk every XML file and check each element decodes |
| `playshakespeare.dtd`, `PlayShakespeare-XML-Specification.pdf` | Upstream schema and spec for the XML |

To use it, open `Package.swift` in Xcode and run the tests, or add the package to an app.

## Credits

The XML editions are from PlayShakespeare.com, copyright 2005 to 2022 PlayShakespeare.com, all rights reserved, released under the [GFDL 1.3](http://www.gnu.org/copyleft/fdl.html). Terms: http://www.playshakespeare.com/about-us. See the specification PDF for the structure of the XML.

## Status

Archived in December 2026 in a repo cleanup.
