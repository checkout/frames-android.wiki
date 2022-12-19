# Frames Android SDK

## Product details
All product related information is stored in `product-config.gradle` file.

 - `productVersion` indicates the library version
   - `productVersion` must contain `-SNAPSHOT` suffix unless the build corresponds to a tagged release
 - `useLocalModuleDependencies` can be used to enable integrating release artefacts from the remote maven repository. (Useful when testing release candidates)
   - Default value is true

## Publishing
This project is integrated with [Jitpack](https://jitpack.io/#checkout/frames-android). Therefore, any branch / commit can be used as the dependency version when integrating the library. (See [Building with Jitpack](https://jitpack.io/docs/#building-with-jitpack) for details)

- **Only releases (i.e. tagged versions on master branch ) are recommended for use in production builds.**
- `master-SNAPSHOT` can be used as the version to evaluate the latest changes that has been merged into the repository.
- `release~X.Y.Z-SNAPSHOT` can be used as the version to evaluate the latest changes that has been merged into a specific release

## Testing

### How to test run tests during development
> Check the [product-config.gradle](https://github.com/checkout/frames-android/blob/master/product-config.gradle) file and make sure the `useLocalModuleDependencies` flag is set to `true`

The following sample applications and demo projects are available to facilitate testing and exercise the capabilities of the library.


| Name | Link to Source | Description |
| ---  | --- | --- |
| Sample App | [app module](https://github.com/checkout/frames-android/tree/master/app) | Application module used to during development |
| Examples Demo App | [demo/examples](https://github.com/checkout/frames-android/tree/master/demos/examples) | Demo app module with examples |
| GooglePay Demo App | [demos/googlepay_example](https://github.com/checkout/frames-android/tree/master/demos/googlepay_example) | GooglePay integration example |


### How to test a release candidate (Pre-release)
1. Modify the [product-config.gradle](https://github.com/checkout/frames-android/blob/master/product-config.gradle) file
    - Change `useLocalModuleDependencies` flag to false
    - Change `framesAndroidDependency` value to `"${productGroupId}:${productArtefactId}:<BRANCH_NAME>-SNAPSHOT"` (Note: Any `/` in <BRANCH_NAME> must be replaced with `~`, Example: In order to test branch `release/X.Y.Z` use `"${productGroupId}:${productArtefactId}:release~X.Y.Z-SNAPSHOT"`)
1. Run tests using the `app` module

### How to test a release build (Post-release)
1. Checkout the release branch and verify `productVersion` reflects the build being tested
1. Modify the [product-config.gradle](https://github.com/checkout/frames-android/blob/master/product-config.gradle) file
    - Change `useLocalModuleDependencies` flag to false
1. Run tests using the `app` module

## Generating Documentation
The project uses [dokka](https://kotlin.github.io/dokka) for document generation tasks. The following types of documents are applicable for the frames-android library
 - Javadoc - Traditional javadoc used an API reference when the library is being used from Java source code.
 - kDocs - kDocs used as an API reference when used in Kotlin source code.

The published version of the documents are available in [master branch/docs](https://github.com/checkout/frames-android/tree/master/docs).

All documentation in the `/docs` directory can be generated using the following custom command
> `./gradlew :android-sdk:dokkaGenerateDocumentation`