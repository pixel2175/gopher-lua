# GopherLua

GopherLua is a Lua VM and compiler written in Go. It provides Go APIs that allow you to embed Lua scripting into Go applications.

This repository is a fork of [yuin/gopher-lua](https://github.com/yuin/gopher-lua).

## Why this fork?

The upstream repository has had limited maintainer activity, [PR #558](https://github.com/yuin/gopher-lua/pull/558), has remained without a review for over a month.

## Purpose

This fork was created specifically for [Merodi](https://github.com/pixel2175/merodi).

Its primary purpose is to provide the Lua runtime required by Merodi and allow us to maintain the changes and improvements needed by that project.

Changes made here will primarily focus on Merodi's requirements rather than serving as a general-purpose continuation of upstream development.

## Upstream

- Original repository: https://github.com/yuin/gopher-lua
- Original author: Yusuke Inuzuka

## License

This project retains the original [MIT License](LICENSE).
