<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/kanokobo/.github/main/profile/images/kanokobo-dark.svg">
    <img alt="kanokobo: open-source tools for computing on encrypted data" src="https://raw.githubusercontent.com/kanokobo/.github/main/profile/images/kanokobo-light.svg" width="640">
  </picture>
</p>

Homomorphic encryption lets a computer work on data it cannot read. kanokobo makes it usable from Python, on the
computers people already have. The name comes from *kōbō* (工房), Japanese for workshop.

## Projects

### [ckksml](https://github.com/kanokobo/ckksml)

Machine learning on encrypted data, with the interface of scikit-learn. A client encrypts its samples, a server computes
the predictions without seeing them, and only the client can decrypt the result.

```python
from ckksml.sklearn import LogisticRegression    # instead of sklearn.linear_model

model = LogisticRegression().fit(X_train, y_train)
model.compile(X_train)                           # chooses the encryption parameters
model.predict(X_test, fhe="execute")             # encrypts, computes on ciphertexts, decrypts
```

[Website](https://ckksml.org) &nbsp;·&nbsp; [Install](https://ckksml.org/install.html) &nbsp;·&nbsp;
[User guide](https://ckksml.org/guide.html) &nbsp;·&nbsp; [Models](https://ckksml.org/models/index.html) &nbsp;·&nbsp;
[Try it in Colab](https://colab.research.google.com/github/kanokobo/ckksml/blob/main/examples/colab_quickstart.ipynb)

### Encryption libraries for Python

Established libraries, compiled for every common system and tested on each of them.

| Package | Library | Schemes |
|---|---|---|
| [any-openfhe](https://github.com/kanokobo/any-openfhe) | [OpenFHE](https://github.com/openfheorg/openfhe-development) | CKKS, BFV, BGV, encrypted logic gates |
| [any-seal](https://github.com/kanokobo/any-seal) | [Microsoft SEAL](https://github.com/microsoft/SEAL) | CKKS, BFV, BGV |
| [any-lattigo](https://github.com/kanokobo/any-lattigo) | [Lattigo](https://github.com/tuneinsight/lattigo) | CKKS, BFV, BGV, lookup tables, several parties |

They run on Linux (x86-64 and ARM64), Windows and macOS (Apple silicon and Intel), with Python 3.12 to 3.14. They were
first made for ckksml and can be used in any project. They are not official packages of those libraries.

These packages are built and tested, and not yet on PyPI. The current release of ckksml, 0.1.0rc1, uses OpenFHE on
Linux x86-64; the next one runs on all three libraries and all of these systems.

## Take part

Questions, bug reports and ideas are welcome in the issues of each repository. To contribute code to ckksml, start with
its [contributing guide](https://github.com/kanokobo/ckksml/blob/main/CONTRIBUTING.md). If a project is useful to you, a
star helps other people find it.

Founded by Bryan Kano. <img src="https://raw.githubusercontent.com/kanokobo/.github/main/profile/images/flag-br.svg" alt="Flag of Brazil" width="20" height="14"> A Brazilian open-source initiative.
