# Frames Android SDK

## Product details
All product related information is stored in `product-config.gradle` file.

 - `productVersion` indicates the library version being built with the current release
   - `productVersion` must contain `-SNAPSHOT` suffix unless the build corresponds to a tagged release
 - `useLocalModuleDependencies` can be used to enable integrating the released artefact from the remote maven repository. (Useful when testing release candidates)

## Publishing
This project is integrated with [Jitpack](https://jitpack.io/#checkout/frames-android). Therefore, any branch / commit can be used as the dependency version when integrating the library. (See [Building with Jitpack](https://jitpack.io/docs/#building-with-jitpack) for details)

- Only releases (i.e. tagged versions) are recommended for use in production builds. All branches / versions are considered mutable and unstable, including the `master` branch
- `master-SNAPSHOT` can be used as the version to evaluate the latest changes that has been merged into the repository.
- `release~X.Y.Z-SNAPSHOT` can be used as the version to evaluate the latest changes that has been merged into a specific release

## Generating Documentation
The project uses [dokka](https://kotlin.github.io/dokka) for document generation tasks. The following types of documents are applicable for the frames-android library
 - Javadoc - Traditional javadoc used an API reference when the library is being used from Java source code.
 - kDocs - kDocs used as an API reference when used in Kotlin source code.

The published version of the documents are available in [master branch/docs](https://github.com/checkout/frames-android/tree/master/docs).

All documentation in the `/docs` directory can be generated using the following custom command
> `./gradlw :android-sdk:dokkaBuildAndExportDocs`