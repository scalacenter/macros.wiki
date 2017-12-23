This is a community-maintained list of projects using scala-reflect macros.

For each project, please try to include a brief explanation or link to details of
- what the macro does
- what `{blackbox,whitebox}.Context.*` APIs the macro uses

## Projects using scala-reflect def macros
- Airframe https://github.com/wvlet/airframe
  - Airframe embeds source code location to logging, extracts class parameters, and generates codes for injecting classes.
    For more details, see how Airframe uses Macros http://wvlet.org/airframe/docs/internals.html1
- Emma https://github.com/emmalanguage/emma uses blackbox macros to translate fragments of Scala code (most importantly for-comprehensions) to optimized dataflows that run on distributed systems like Spark and Flink. It applies a lot of holistic tree transformations and relies on smart constructors for typed trees to preserve type information between phases.
- macwire implements compile-time dependency injection with Scala macros https://github.com/adamw/macwire2
- Magnolia https://github.com/propensive/magnolia uses a whitebox macro for type class derivation, i.e. to influence implicit search.
- Play JSON extracts type information (case class names and types for mapping JSON and case classes) https://github.com/playframework/play-json
- Shapeless https://github.com/milessabin/shapeless (mostly whitebox macro usage)
- singleton-ops https://github.com/fthomas/singleton-ops provides typelevel operations. The library heavily uses whitebox macros to create a new type from dependency between existing types. 
- specs2 https://github.com/etorreborre/specs2 for string interpolation (to include positions), case class matchers, typecheck code, capture code.
- [sqlest](https://github.com/jhc-systems/sqlest) uses whitebox macros to return an object containing an apply method corresponding to the case class the user wishes to extract from an SQL result set.
- [gopher](https://github.com/rssh/scala-gopher) uses blackbox macros for organization of async function compositions and channel API.  
- [scala-async](https://github.com/scala/scala-async)  ANF transform of scala code 
- [feature.scala](https://github.com/ThoughtWorksInc/feature.scala) uses blackbox macros for generating the instance of `Constructor` type class.
- [ThoughtWorks Each](https://github.com/ThoughtWorksInc/each) uses blackbox macros for converting native imperative syntax to scalaz's monadic expressions.
- [Binding.scala](https://github.com/ThoughtWorksInc/Binding.scala) uses blackbox macros for creating data-binding expressions in `Binding { ... }` block.
- [refined](https://github.com/fthomas/refined) uses blackbox macros to check if literal values conform to predicates at compile-time
- [enumeratum](https://github.com/lloydmeta/enumeratum) uses a blackbox macro to generate a list of all subclasses of a sealed trait
- [slick](https://github.com/slick/slick)
- [scalatest](http://www.scalatest.org/) extensively uses macros:
  * [Line numbers](https://github.com/scalatest/scalatest/blob/d40d278f2bb8e73431b942d87881fb6dbab75cb9/common-test/src/main/scala/org/scalatest/LineNumberMacro.scala) (whitebox?)
  * [to test whether a piece of code compiles/not compiles](https://github.com/scalatest/scalatest/blob/d461f18d428fc35ddf6653a2ed83cc2db67d98f3/scalatest/src/main/scala/org/scalatest/CompileMacro.scala)
  * [To turn an expressions like `assert(1 == 2)` into a human readable error](https://github.com/scalatest/scalatest/blob/4d785a085717444436fc5a1fa4736e9d2651a300/scalatest/src/main/scala/org/scalatest/AssertionsMacro.scala) like `assertion failed, 1 does not equal 2`
- [AVSystem commons](https://github.com/AVSystem/scala-commons) used by the [Udash Framework](https://gitter.im/UdashFramework/udash-core) (blackbox macros only):
  * [GenCodec](https://github.com/AVSystem/scala-commons/blob/master/commons-macros/src/main/scala/com/avsystem/commons/macros/serialization/GenCodecMacros.scala) - essentially a yet-another-macro-derived-typeclass-based serialization library (more info in [documentation](https://github.com/AVSystem/scala-commons/blob/master/docs/GenCodec.md))
  * [RPC framework](https://github.com/AVSystem/scala-commons/blob/master/commons-macros/src/main/scala/com/avsystem/commons/macros/rpc/RPCFrameworkMacros.scala) - macros are used to generate typesafe proxies for RPC traits, serialization and deserialization between "real" and "raw" calls and generation of RPC metadata (more info in [documentation](https://github.com/AVSystem/scala-commons/blob/master/docs/RPCFramework.md))