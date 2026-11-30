> [!IMPORTANT]
> 🧊 **This project is archived and no longer developed or maintained by Target.** 🧊
>
> Target has discontinued public investment in Vela and is no longer accepting contributions here.
>
> As free, open-source software, you're welcome to fork and continue development independently. To avoid confusion with Target's internal fork, please rename and rebrand any fork before publishing it.
>
> Questions can be directed to `#vela` on the Gophers Slack workspace, which will remain available during the transition.
>
> The README as of the archival date is preserved unchanged below for historical reference.

# vela-openssh

[![license](https://img.shields.io/crates/l/gl.svg)](../LICENSE)
[![GoDoc](https://godoc.org/github.com/go-vela/vela-openssh?status.svg)](https://godoc.org/github.com/go-vela/vela-openssh)
[![Go Report Card](https://goreportcard.com/badge/go-vela/vela-openssh)](https://goreportcard.com/report/go-vela/vela-openssh)
[![codecov](https://codecov.io/gh/go-vela/vela-openssh/branch/main/graph/badge.svg)](https://codecov.io/gh/go-vela/vela-openssh)

A set of Vela plugins designed to make common SSH and SCP actions easy to do within the Vela CI environment.

Internally, these plugins are wrappers around the [OpenSSH](https://www.openssh.com/) `scp` and `ssh` binaries. To assist in some functionality there is also an additional use of the [`sshpass`](https://linux.die.net/man/1/sshpass) utility.

## Documentation

For installation and usage, please [visit our docs](https://go-vela.github.io/docs).

## Contributing

We are always welcome to new pull requests!

Please see our [contributing](CONTRIBUTING.md) docs for further instructions.

## Support

We are always here to help!

Please see our [support](SUPPORT.md) documentation for further instructions.

## Copyright and License

```
Copyright 2022 Target Brands, Inc.
```

[Apache License, Version 2.0](../LICENSE)
