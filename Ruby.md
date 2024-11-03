## [Ruby]

**Ruby** is a dynamic, open source programming language with a focus on simplicity and productivity. It has an elegant syntax that is natural to read and easy to write. It came to popularity with the release of the [Rails] framework.

```bash
brew install ruby
```

### Version management

Any of these approaches are valid.

* [Ruby Environment Manager][rbenv] (`rbenv`)
* [Ruby Version Manager][rvm] (`rvm`) — Abandoned.
* Via [[ Homebrew | Installing Homebrew ]]:
    ```bash
    brew search ruby | grep -E "^(ruby$|ruby@)" | sort --version-sort
    brew install ruby # Or ruby@{VERSION}
    ```

### Package managers

#### [RubyGems]

**RubyGems** allows you to easily download, install, and use ruby software packages on your system. The software package is called a “gem” which contains a packaged Ruby application or library.

Unless you want it, I would recommend NOT installing gem documentation as it can speed-up your installation.

```bash
echo 'gem: --no-document' >> ~/.gemrc
```

Update RubyGems itself, as well as any installed gems.

> [!CAUTION]
> There is a known conflict with having the `binutils` package installed via Homebrew.
>
> <details>
> <summary>See instructions for temporary removal…</summary><br>
>
> To see if the `binutils` package is installed, run the following command:
>
> ```bash
> brew list | grep -E "^binutils$" 1>/dev/null && echo "installed" || echo "not installed"
> ```
>
> * If the result is _not installed_, then there is nothing to do. Carry on.
>
> * If the result is _installed_, you will need to (temporarily) uninstall binutils. (`brew unlink` may not work.)
>
>     ```bash
>     brew uninstall binutils
>
>     which ar # MUST be /usr/bin/ar
>     ```
>
> </details>

```bash
gem update --system
gem update
```

```bash
# Add dependencies
gem install rake rails

# Install dependencies
gem install
```

[rbenv]: https://rbenv.org
[Ruby]: https://www.ruby-lang.org
[rvm]: https://rvm.io
[Rails]: https://rubyonrails.org
[RubyGems]: https://rubygems.org
