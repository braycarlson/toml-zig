# toml-zig

<p align="center">
    <em>A TOML parser and writer for Zig.</em>
</p>

<p align="center">
    <a href="build.zig.zon"><img alt="zig" src="https://img.shields.io/badge/zig-0.17.1%2B-blue.svg?style=flat-square"></a>
    <a href="LICENSE"><img alt="license" src="https://img.shields.io/badge/license-MIT-blue.svg?style=flat-square"></a>
</p>

<p align="center">
    <a href="examples"><strong>Examples</strong></a>
</p>

<br>

toml-zig decodes a TOML document into Zig types and encodes them as TOML. An edit preserves the comments, whitespace and order of the file, which allows an application to update a configuration file that is also edited by hand. The library supports TOML 1.0 and 1.1, and it is tested against toml-test.
