# Changelog

## [1.2.1](https://github.com/kanagawa-community/wezterm/compare/1.2.0..1.2.1) - 2026-12-14

### Bug Fixes

- replace the tab bar on a second apply, repair lint CI (#11) - ([5fd3fa9](https://github.com/kanagawa-community/wezterm/commit/5fd3fa9fbc32858592cd42c5e45fb6194ad17ace)) - [@sravioli](https://github.com/sravioli)
- replace the tab bar colours on a second apply_to_config - ([d0484a5](https://github.com/kanagawa-community/wezterm/commit/d0484a503a6fd2636e2d2f6e1e55833f41d253f9)) - [@sravioli](https://github.com/sravioli)

### Documentation

- add minit.lua for reproducing bugs (#9) - ([f19325e](https://github.com/kanagawa-community/wezterm/commit/f19325e227dd01add06d78d6c8f1c62c62902c88)) - [@sravioli](https://github.com/sravioli)
- add minit.lua for reproducing bugs - ([ae21bc4](https://github.com/kanagawa-community/wezterm/commit/ae21bc45bea99a40a143ebd169a7837034ecdea7)) - [@sravioli](https://github.com/sravioli)

### Continuous Integration

- install selene from its release binary and pin stylua - ([4a66248](https://github.com/kanagawa-community/wezterm/commit/4a66248e5c19b08e2c173a94028aadd0299d687e)) - [@sravioli](https://github.com/sravioli)

### Style

- wrap a comment over the line limit - ([850417d](https://github.com/kanagawa-community/wezterm/commit/850417d06ae5d6b0a438725cbe630d93c973ab57)) - [@sravioli](https://github.com/sravioli)

---

## [1.2.0](https://github.com/kanagawa-community/wezterm/compare/1.1.1..1.2.0) - 2026-11-16

### Features

- (**api**) color the fancy tab bar (#7) - ([19e32b4](https://github.com/kanagawa-community/wezterm/commit/19e32b459b75a4b10f3c0fc71b6c7a57d364826a)) - [@sravioli](https://github.com/sravioli)
- (**api**) color the fancy tab bar - ([86ea910](https://github.com/kanagawa-community/wezterm/commit/86ea910eef40d7c5fae5040769ab4ca1d2a2a47e)) - [@sravioli](https://github.com/sravioli)

### Documentation

- (**readme**) align the option and API tables - ([e78006a](https://github.com/kanagawa-community/wezterm/commit/e78006a8fdb2107e4e6925e415df6651ef15cb32)) - [@sravioli](https://github.com/sravioli)
- document working-tree local checkout setup (#6) - ([f575d8e](https://github.com/kanagawa-community/wezterm/commit/f575d8e44ce8ba86a40b592a6fe7635be476e9dd)) - [@sravioli](https://github.com/sravioli)
- document working-tree local checkout setup - ([6ba6024](https://github.com/kanagawa-community/wezterm/commit/6ba6024debfd98eacb34959007b59118b4e95865)) - [@sravioli](https://github.com/sravioli)

---

## [1.1.1](https://github.com/kanagawa-community/wezterm/compare/1.1.0..1.1.1) - 2026-11-15

### Performance Improvements

- (**bootstrap**) keep plugin list across reloads (#4) - ([035c105](https://github.com/kanagawa-community/wezterm/commit/035c1052b0a32c7b5a849041d0a3d92621e71d79)) - [@sravioli](https://github.com/sravioli)
- (**bootstrap**) keep plugin list across reloads - ([92225b1](https://github.com/kanagawa-community/wezterm/commit/92225b105c20fc5bb21eda86de523755410c9700)) - [@sravioli](https://github.com/sravioli)

---

## [1.1.0](https://github.com/kanagawa-community/wezterm/compare/1.0.3..1.1.0) - 2026-11-12

### Features

- generate the color schemes from the shared palette (#2) - ([2118f56](https://github.com/kanagawa-community/wezterm/commit/2118f56c20dedefd984d3679b2ac75ad700efcca)) - [@sravioli](https://github.com/sravioli)
- generate the color schemes from the shared palette - ([01774c4](https://github.com/kanagawa-community/wezterm/commit/01774c4e78b5c63361736c49f1b62c94c790a713)) - [@sravioli](https://github.com/sravioli)

### Performance Improvements

- (**bootstrap**) share plugin discovery snapshot - ([ad329cb](https://github.com/kanagawa-community/wezterm/commit/ad329cba2d6376c781cc342f96f767ba01f5bdee)) - [@sravioli](https://github.com/sravioli)

### Documentation

- reword the README and fix stale comments - ([826d658](https://github.com/kanagawa-community/wezterm/commit/826d6580fa8bc6591d27d7262bfc96b9b9b77204)) - [@sravioli](https://github.com/sravioli)

### Continuous Integration

- leave the generated themes out of the TOML format check - ([2446398](https://github.com/kanagawa-community/wezterm/commit/244639877334f38f2fc0e01f9c45f020c6ca9afe)) - [@sravioli](https://github.com/sravioli)

### Style

- format selene.toml - ([4bc1668](https://github.com/kanagawa-community/wezterm/commit/4bc1668070a148b80eafa8ba04a9028d1f2867a1)) - [@sravioli](https://github.com/sravioli)

---

## [1.0.3](https://github.com/kanagawa-community/wezterm/compare/1.0.2..1.0.3) - 2026-05-14

### Features

- (**api**) add registration and appearance helpers - ([ce8d83a](https://github.com/kanagawa-community/wezterm/commit/ce8d83a7579f86ba2506d9dc7dda77472c9f023a)) - [@sravioli](https://github.com/sravioli)

### Documentation

- (**github**) add pull request templates - ([fe20788](https://github.com/kanagawa-community/wezterm/commit/fe20788b686b95cb3a5e429a3955c3b5e1076b47)) - [@sravioli](https://github.com/sravioli)
- (**github**) polish issue templates - ([ba8a362](https://github.com/kanagawa-community/wezterm/commit/ba8a36279e0e8f17078e89862960c7419770e611)) - [@sravioli](https://github.com/sravioli)
- (**lua**) polish comment wording - ([07068b9](https://github.com/kanagawa-community/wezterm/commit/07068b9783681ae0672d365088531acd6d15477f)) - [@sravioli](https://github.com/sravioli)
- (**readme**) document registration and appearance helpers - ([7148ba0](https://github.com/kanagawa-community/wezterm/commit/7148ba0837cf57fea10be9c2b1b8d55b6962c5d6)) - [@sravioli](https://github.com/sravioli)
- (**readme**) improve readme consistency - ([34693db](https://github.com/kanagawa-community/wezterm/commit/34693db4f8bb1af44a33f169807d874c6641f536)) - [@sravioli](https://github.com/sravioli)
- (**readme**) improve readme clarity - ([cc1dbc9](https://github.com/kanagawa-community/wezterm/commit/cc1dbc9650e3a1ddadac9c86496afe9d3c6592ea)) - [@sravioli](https://github.com/sravioli)

---

## [1.0.2](https://github.com/kanagawa-community/wezterm/compare/1.0.0..1.0.2) - 2026-04-10

### Features

- streamline configuration files - ([2214a00](https://github.com/kanagawa-community/wezterm/commit/2214a00dda5d261736903476d5f8dfc218bc8624)) - [@sravioli](https://github.com/sravioli)

### Documentation

- update README with type annotations and additional badge - ([97524d9](https://github.com/kanagawa-community/wezterm/commit/97524d98042e6fad73c27fa734f108d1a94f3245)) - [@sravioli](https://github.com/sravioli)

---

## [1.0.0](https://github.com/kanagawa-community/wezterm/compare/0.1.0..1.0.0) - 2026-03-31

### Bug Fixes

- (**cocogitto**) set correct repository name - ([a176bbb](https://github.com/kanagawa-community/wezterm/commit/a176bbb0aed6c303fc03b274c2a7c11d5f736ba1)) - [@sravioli](https://github.com/sravioli)

---

## [0.1.0](https://github.com/kanagawa-community/wezterm/compare/01d238a002137b8c5f1b4ae25d5e06bf546ba09d..0.1.0) - 2026-03-20

### Features

- add kanagawa schemes and api - ([d75c08e](https://github.com/kanagawa-community/wezterm/commit/d75c08e90c66a311c049afd8dcab93598220ee44)) - [@sravioli](https://github.com/sravioli)

### Bug Fixes

- (**api**) prevent overwriting user defined colors - ([0bdb530](https://github.com/kanagawa-community/wezterm/commit/0bdb5307a384a4fd6359f57d65196c46b29af005)) - [@sravioli](https://github.com/sravioli)
- (**schemes**) add missing colors - ([229a0a5](https://github.com/kanagawa-community/wezterm/commit/229a0a5c73ac237847e2cf03de8ffd8b8c5184f9)) - [@sravioli](https://github.com/sravioli)
- apply to config.color_schemes and color_scheme - ([de7e79d](https://github.com/kanagawa-community/wezterm/commit/de7e79d39c401196fe7ca19f5852c3b4b0874e3f)) - [@sravioli](https://github.com/sravioli)

### Documentation

- (**readme**) fix kanagawa.nvim name - ([4841b63](https://github.com/kanagawa-community/wezterm/commit/4841b63c472e0275c4ec2e9c49a6930e84c9bea3)) - [@sravioli](https://github.com/sravioli)
- (**readme**) add coverage badge - ([a1d445e](https://github.com/kanagawa-community/wezterm/commit/a1d445ea94b62ccd78ba57b77570db7f23d428c6)) - [@sravioli](https://github.com/sravioli)
- update readme - ([63a459b](https://github.com/kanagawa-community/wezterm/commit/63a459b279256cfe5d44f6ae79186cf57e36a66f)) - [@sravioli](https://github.com/sravioli)
- add documentation - ([023d8ef](https://github.com/kanagawa-community/wezterm/commit/023d8ef50593c68babf5e20ef4053ed2a70586eb)) - [@sravioli](https://github.com/sravioli)

### Tests

- add more api tests - ([d0c6516](https://github.com/kanagawa-community/wezterm/commit/d0c651669a2cdd860246edd59fb6fb8728531784)) - [@sravioli](https://github.com/sravioli)
- add test to cover api - ([8f0590f](https://github.com/kanagawa-community/wezterm/commit/8f0590f1cf03aa6d3ddd81b228a89c9df214a66f)) - [@sravioli](https://github.com/sravioli)

### Continuous Integration

- add lint and test jobs - ([b7473af](https://github.com/kanagawa-community/wezterm/commit/b7473afe899d1b932e546db47c05c67bd0f95eea)) - [@sravioli](https://github.com/sravioli)
