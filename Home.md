# Frames Android SDK

## Product details
All product related information is stored in `product-config.gradle` file.

 - `productVersion` indicates the library version being built with the current release
   - `productVersion` must contain `-SNAPSHOT` suffix unless the build corresponds to a tagged release
 - `useLocalModuleDependencies` can be used to enable integrating the released artefact from the remote maven repository. (Useful when testing release candidates)

## Generating Documentation
The project uses [dokka](https://kotlin.github.io/dokka) for document generation tasks. The following types of documents are applicable for the frames-android library
 - Javadoc - Traditional javadoc used an API reference when the library is being used from Java source code.
 - kDocs - kDocs used as an API reference when used in Kotlin source code.

The published version of the documents are available in [master branch/docs](https://github.com/checkout/frames-android/tree/master/docs).

All documentation in the `/docs` directory can be generated using the following custom command
> `./gradlw :android-sdk:dokkaBuildAndExportDocs`