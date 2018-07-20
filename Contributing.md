This page lists recommendations and requirements for how to best contribute to Octopus Prime. We strive to obey these as best as possible. As always, thanks for contributing – we hope these guidelines make it easier and shed some light on our approach and processes.

# Issues, requests & ideas

Use [Issues](https://github.com/salesforce/op/issues) page to submit issues, enhancement requests and discuss ideas.

# Contributing

1. **Search** for an existing issue. If none exists, create a new issue so that other contributors can keep track of what you are trying to add/fix and offer suggestions (or let you know if there is already an effort in progress).
2. **Fork** the Octopus Prime repo.
3. **Clone** the forked repo to your machine.
4. **Commit** changes to your own branch.
5. **Push** your work back up to your fork.
6. **Submit** a [Pull Request](https://github.com/salesforce/op/pulls) against the `master` branch and refer to the issue(s) you are fixing.

Try not to pollute your pull request with unintended changes. Keep it simple and small.

> **NOTE**: Be sure to [sync your fork](https://help.github.com/articles/syncing-a-fork/) before making a pull request.

# Contribution Checklist

- [x] Clean, simple, well styled code
- [x] Comments
  - Module-level comments
  - Function-level comments
  - Comments on complex blocks of code or algorithms (include references to sources)
- [x] Tests
  - Increase code coverage, not versa.
  - Use [ScalaTest](http://www.scalatest.org/) with `FlatSpec` and `PropSpec`.
  - Use our testkit that contains a bunch of testing facilities you would need. Simply `import com.salesforce.op.test._` and borrow inspiration from existing tests.
- [x] Dependencies
  - Good licenses (ok to use): BSD, Apache 2.0, MIT, ISC, MPL
  - Maybe ok licenses (we need to check with legal): GPL v2, LGPL
  - Bad licenses (cannot use): GPL v3, Affero GPL

# Code of Conduct
Follow the [Apache code of conduct](https://www.apache.org/foundation/policies/conduct.html).

# License
By contributing your code, you agree to license your contribution under the terms of the [BSD 3-Clause](License).