<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/enkando/.github/main/profile/images/enkando-dark.svg">
    <img alt="enkando: exotic technology, made practical" src="https://raw.githubusercontent.com/enkando/.github/main/profile/images/enkando-light.svg" width="640">
  </picture>
</p>

Some technologies sound like science fiction long after the science is done. enkando takes them out of the research
papers and turns them into tools that anyone can install, read and build on.

We start with computers that work on data they cannot read.

## Encrypted computing

### [ckksml](https://github.com/enkando/ckksml)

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
[Try it in Colab](https://colab.research.google.com/github/enkando/ckksml/blob/main/examples/colab_quickstart.ipynb)

### Encryption libraries for Python

Established libraries, compiled for every common system and tested on each of them.

| Package | Library | Schemes |
|---|---|---|
| [any-openfhe](https://github.com/enkando/any-openfhe) | [OpenFHE](https://github.com/openfheorg/openfhe-development) | CKKS, BFV, BGV, encrypted logic gates |
| [any-seal](https://github.com/enkando/any-seal) | [Microsoft SEAL](https://github.com/microsoft/SEAL) | CKKS, BFV, BGV |
| [any-lattigo](https://github.com/enkando/any-lattigo) | [Lattigo](https://github.com/tuneinsight/lattigo) | CKKS, BFV, BGV, lookup tables, several parties |

They run on Linux (x86-64 and ARM64), Windows and macOS (Apple silicon and Intel), with Python 3.12 to 3.14. They were
first made for ckksml and can be used in any project. They are not official packages of those libraries.

```bash
pip install any-openfhe any-seal any-lattigo    # each one works on its own
pip install "ckksml[all-backends]"              # ckksml with the three of them
```

## Take part

Questions, bug reports and ideas are welcome in the issues of each repository. To contribute code to ckksml, start with
its [contributing guide](https://github.com/enkando/ckksml/blob/main/CONTRIBUTING.md). If a project is useful to you, a
star helps other people find it.

Founded by Bryan Kano. <img src="https://raw.githubusercontent.com/enkando/.github/main/profile/images/flag-br.svg" alt="Flag of Brazil" width="20" height="14"> A Brazilian open-source initiative.
