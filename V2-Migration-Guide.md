Following the release of macOS 12.3, Apple has decided [not to include builtin Python](https://developer.apple.com/documentation/macos-release-notes/macos-12_3-release-notes#Python) this workflow make use of.

Therefore, in order to make workflow continues to work, you now need to install `python3` by yourselves.

To make things more smoothly and consistent, only homebrew python is supported.

## 1. Install Homebrew

Install Homebrew following the [official guide](https://brew.sh/)

## 2. Install Python 3 with Homebrew

```shell
brew install python
```

Normally, any Python 3 should work

## Final Notes

* For advanced user, you can manually change the python3 executable used, but I can't guarantee everything to work as expected
* Try a clean reinstall of the workflow and python if it failed. Open an issue and detail your macOS, Alfred, Python version if you still can't make it to work, and I'll see if I can help ASAP
* If you like my work, consider buy me a coffee by pressing the ❤️ Sponsor button on the top
