# Kano Kobo

Open-source tools for computing on encrypted data. *Kōbō* (工房) is Japanese for workshop.

## Projects

| Repository | What it is |
|---|---|
| [ckksml](https://github.com/kanokobo/ckksml) | Encrypted inference for scikit-learn, XGBoost and PyTorch models with the CKKS scheme |
| [any-openfhe](https://github.com/kanokobo/any-openfhe) | OpenFHE for Python on Linux, Windows and macOS |
| [any-seal](https://github.com/kanokobo/any-seal) | Microsoft SEAL for Python on Linux, Windows and macOS |
| [any-lattigo](https://github.com/kanokobo/any-lattigo) | Lattigo for Python on Linux, Windows and macOS |

The three `any-` packages were first made for ckksml, but they do not depend on it and can be used in any project. They
are not official packages of OpenFHE, Microsoft SEAL or Lattigo.

## ckksml

<p align="center">
  <a href="https://ckksml.org">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/kanokobo/.github/main/profile/images/banner-dark.svg">
      <img alt="ckksml" src="https://raw.githubusercontent.com/kanokobo/.github/main/profile/images/banner-light.svg" width="560">
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://ckksml.org"><b>ckksml.org</b></a> &nbsp;·&nbsp;
  <a href="https://ckksml.org/install.html">Install</a> &nbsp;·&nbsp;
  <a href="https://ckksml.org/guide.html">User guide</a> &nbsp;·&nbsp;
  <a href="https://ckksml.org/models/index.html">Models</a> &nbsp;·&nbsp;
  <a href="https://ckksml.org/demos.html">Live demos</a>
</p>

With **ckksml**, a client encrypts its samples, a server computes the predictions without ever seeing the data, and only
the client can decrypt the result.

If you know scikit-learn, you already know most of it:

```python
from ckksml.sklearn import LogisticRegression    # instead of sklearn.linear_model

model = LogisticRegression().fit(X_train, y_train)
model.compile(X_train)                           # chooses the encryption parameters
model.predict(X_test, fhe="execute")             # encrypts, computes on ciphertexts, decrypts
```

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/kanokobo/ckksml/blob/main/examples/colab_quickstart.ipynb)
&nbsp;A complete example in the browser, with nothing to install.

### Platforms

The next release of ckksml runs natively, without a compiler, on three encryption libraries:

| System | OpenFHE | Lattigo | Microsoft SEAL | Python |
|---|:-:|:-:|:-:|---|
| Linux x86-64 and ARM64 | ✓ | ✓ | ✓ | 3.12, 3.13, 3.14 |
| Windows x86-64 | ✓ | ✓ | ✓ | 3.12, 3.13, 3.14 |
| macOS, Apple silicon and Intel | ✓ | ✓ | ✓ | 3.12, 3.13, 3.14 |

Its packages are built and tested, and not yet on PyPI. The current release, 0.1.0rc1, has OpenFHE on Linux x86-64;
see [how to install it](https://ckksml.org/install.html) on each system.

## Get involved

Questions, bug reports and ideas are welcome in the [issues](https://github.com/kanokobo/ckksml/issues). To contribute
code, start with the [contributing guide](https://github.com/kanokobo/ckksml/blob/main/CONTRIBUTING.md). If ckksml is
useful to you, a star helps other people find it.

<img src="https://raw.githubusercontent.com/kanokobo/.github/main/profile/images/flag-br.svg" alt="Flag of Brazil" width="20" height="14"> &nbsp;A Brazilian open-source initiative.
