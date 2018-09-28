* For each of the following crates:
  * [core-foundation-sys](https://github.com/servo/core-foundation-rs/commits/master/core-foundation-sys)
  * [core-foundation](https://github.com/servo/core-foundation-rs/commits/master/core-foundation)
  * [core-graphics](https://github.com/servo/core-foundation-rs/commits/master/core-graphics)
  * [core-text](https://github.com/servo/core-foundation-rs/commits/master/core-text)
  * [io-surface](https://github.com/servo/core-foundation-rs/commits/master/io-surface)
  * [cocoa](https://github.com/servo/core-foundation-rs/commits/master/cocoa)

* Since the last release, are there any changes that:
  * add new public types/modules -> _minor update_
  * remove public types/modules -> _major update_
  * modify public fields/members of public types -> _major update_
  * modify public API (change types of arguments or return value in any way) -> _major update_
  * perform a major version update of a dependency that is exposed in a public type/API -> _major update_
  * perform an explicit minor version update of a dependency that is exposed in a public type/API -> _major update_
  * modify private types/APIs/implementations -> _minor update_
  * remove private types/functions/methods -> _minor update_
  * remove implementation from a public type of a public trait -> _major update_

* If any changes yield a _major update_,:
  * for a version matching _0.x.y_, change it to _0.(x + 1).0_
  * for a version matching _x.y.z_, change it to _(x + 1).0_
* Otherwise:
  * for a version matching _0.x.y_, change it to _0.x.(y + 1)_
  * for a version matching _x.y.z_, change it to _x.y.(z + 1)_

* Given crate with name `crate` and new version `x.y.z`, tag the new git revision with `[crate]-v[x.y.z]`