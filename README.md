# HASNAIN-
FRP 
# Working with the container registry

You can store and manage Docker and OCI images in the Container registry.

## About the Container registry

The Container Registry stores container images within your organization or personal account and allows you to associate an image with a repository. You can choose whether to inherit permissions from a repository or configure granular permissions independently of a repository. You can also access public container images anonymously.

## About support for the Container registry

The Container registry currently supports the following image container formats:

* [Docker Image Manifest V2, model 2](https://docs.docker.com/registry/spec/manifest-v2-2/)
* [Open Container Initiative (OCI) specifications](https://github.com/opencontainers/image-spec)

When you install or publish a Docker image, the Container registry is compatible with outer layers, such as Windows images.

## Authenticate in the Container registry

> \[!NOTE]
GitHub Packages only supports authentication using a personal access token (classic). For more information, see [Managing personal access tokens](/es/authentication/keeping-your-account-and-data-secure/creating-a-personal-access-token).

You need an access token to publish, install, and delete private, internal, and public packages.

You can use a personal access token (classic) to authenticate to GitHub Packages or the GitHub API. When you create a personal access token (classic), you can assign different scopes to the token depending on your needs. For more information about package-related scopes for a personal access token (classic), see [About permissions for GitHub Packages](/en/packages/learn-github-packages/about-permissions-for-github-packages#about-scopes-and-permissions-for-package-registries).

To authenticate to a GitHub Packages registry within a GitHub Actions workflow, you can use:

* `GITHUB_TOKEN` to publish the packages associated with the workflow repository.
* A personal access token (classic) with at least `read:packages` scope to install packages associated with other private repositories (`GITHUB_TOKEN` can be used if the repository has read access to the package. See [Configuring a package's visibility and access control](/es/packages/learn-github-packages/configuring-a-packages-access-control-and-visibility)).

### Authentication in a GitHub Actions workflow

This registry supports granular permissions. For registries that support granular permissions, if your GitHub Actions workflow uses a personal access token to authenticate to a registry, we strongly recommend updating your workflow to use `GITHUB_TOKEN`. For guidance on updating your workflows that authenticate to a registry with a personal access token, see [Publish and install a package with GitHub Actions](/es/packages/managing-github-packages-using-github-actions-workflows/publishing-and-installing-a-package-with-github-actions#upgrading-a-workflow-that-accesses-a-registry-using-a-personal-access-token).

> \[!NOTE]
The ability for GitHub Actions workflows to delete and restore packages using the REST API is currently in public preview and is subject to change.

You can use a `GITHUB_TOKEN` in a GitHub Actions workflow to delete or restore a package using the REST API, provided the token has `admin` permission for the package. Repositories that publish packages through a workflow, and repositories that have explicitly connected to packages, are automatically granted `admin` permission for the packages in the repository.

For more information about `GITHUB_TOKEN`, see [Using GITHUB_TOKEN for authentication in workflows](/es/actions/security-guides/automatic-token-authentication#using-the-github_token-in-a-workflow). For more information about best practices when using a record in actions, see [Secure usage reference](/es/actions/security-guides/security-hardening-for-github-actions#considering-cross-repository-access).

You can also choose to grant package access permissions independently for GitHub Codespaces and GitHub Actions. For more information, see [Configure package visibility and access control](/es/packages/learn-github-packages/configuring-a-packages-access-control-and-visibility#ensuring-codespaces-access-to-your-package) and [Configure package visibility and access control](/es/packages/learn-github-packages/configuring-a-packages-access-control-and-visibility#ensuring-workflow-access-to-your-package).

### Authentication with a personal access token (classic)

> \[!NOTE]
GitHub Packages only supports authentication using a personal access token (classic). For more information, see [Managing personal access tokens](/es/authentication/keeping-your-account-and-data-secure/creating-a-personal-access-token).

1. Create or use an existing personal access token (classic) with the appropriate scopes for the tasks you want to perform. If your organization requires SSO, you must enable it for your new token.

   > \[!NOTE]
   By default, when you select the `write:packages` scope of your personal access token (classic) in the user interface, the `repo` scope is also selected. The `repo` scope provides broad and unnecessary access, which we recommend you avoid using, particularly for GitHub Actions workflows. For more information, see the [Security hardening reference](/es/actions/security-guides/security-hardening-for-github-actions#considering-cross-repository-access). As a workaround, you can select only the `write:packages` scope of your personal access token (classic) in the user interface using this URL: `https://github.com/settings/tokens/new?scopes=write:packages`.

   * Select the `read:packages` scope to download container images and read their metadata.
   * Select the `write:packages` scope to download and upload container images, as well as to read and write their metadata.
   * Select the `delete:packages` scope to delete container images.

   For more information, see [Managing personal access tokens](/es/authentication/keeping-your-account-and-data-secure/creating-a-personal-access-token).

2. Save your personal access token (classic). We recommend saving your token as an environment variable.

   ```shell
   export CR_PAT=YOUR_TOKEN
   ```

3. Using the CLI for your container type, log in to the Container registry service at `ghcr.io`.

   ```shell
   $ echo $CR_PAT | docker login ghcr.io -u USERNAME --password-stdin
   Login Successful
   ```

## Upload container images

This example inserts the latest version of `IMAGE_NAME`.

```shell
docker push ghcr.io/NAMESPACE/IMAGE_NAME:latest
```

Replace `NAMESPACE` with the name of the personal account or organization to which you wish to assign an image scope.

In this example, version `2.5` of the image is inserted.

```shell
docker push ghcr.io/NAMESPACE/IMAGE_NAME:2.5
```

When you publish a package for the first time, its default visibility is private. To change its visibility or set access permissions, see [Configure package visibility and access control]. You can link a published package to a repository using the user interface or the command line. For more information, see [Connect a repository to a package].

When you insert a container image from the command line, the image is not linked to a repository by default. This is the case even if you label the image with a namespace that matches the repository name, such as `ghcr.io/octocat/my-repo:latest`.

The simplest way to connect a repository to a container package is to publish the package from a workflow using `${{secrets.GITHUB_TOKEN}}`, as the repository containing that workflow is automatically linked. Note that `GITHUB_TOKEN` will not have permission to push the package if you have previously pushed a package to the same namespace but haven't connected that package to the repository.

To connect a repository when publishing an image from the command line, and to ensure that `GITHUB_TOKEN` has the appropriate permissions when using a GitHub Actions workflow, it's recommended to add the `org.opencontainers.image.source` tag to your Dockerfile. For more information, see "[Labeling container images](#labelling-container-images)" in this article and "[Publishing and installing a package with GitHub Actions](/es/packages/managing-github-packages-using-github-actions-workflows/publishing-and-installing-a-package-with-github-actions)".

## Extract container images

### Extract by summary

To ensure that you always use the same image, you can specify the exact version of the container image you want to extract according to its SHA value of `digest`.

1. To find the SHA value of a hash, use `docker inspect` or `docker pull` and copy the SHA value after `Digest:`.

   ```shell
   docker inspect ghcr.io/NAMESPACE/IMAGE_NAME
   ```

   Replace `NAMESPACE` with the name of the personal account or organization to which an image scope is assigned.

2. Delete the image locally according to your needs.

   ```shell
   docker rmi ghcr.io/NAMESPACE/IMAGE_NAME:latest
   ```

3. Extract the container image with `@YOUR_SHA_VALUE` after the image name.

   ```shell
   docker pull ghcr.io/NAMESPACE/IMAGE_NAME@sha256:82jf9a84u29hiasldj289498uhois8498hjs29hkuhs
   ```

### Extract by name

```shell
docker pull ghcr.io/NAMESPACE/IMAGE_NAME
```

Replace `NAMESPACE` with the name of the personal account or organization to which an image scope is assigned.

### Extract by name and version

Example Docker CLI that shows an image extracted by its name and version tag `1.14.1`:

```shell
$ docker pull ghcr.io/NAMESPACE/IMAGE_NAME:1.14.1
> 5e35bd43cf78: Pull complete
> 0c48c2209aab: Pull complete
> fd45dd1aad5a: Pull complete
> db6eb50c2d36: Pull complete
> Digest: sha256:ae3b135f133155b3824d8b1f62959ff8a72e9cf9e884d88db7895d8544010d8e
> Status: Downloaded newer image for ghcr.io/NAMESPACE/IMAGE_NAME/release:1.14.1
> ghcr.io/NAMESPACE/IMAGE_NAME/release:1.14.1
```

Replace `NAMESPACE` with the name of the personal account or organization to which an image scope is assigned.

### Extract by name and latest version

```shell
$ docker pull ghcr.io/NAMESPACE/IMAGE_NAME:latest
> latest: Pulling from NAMESPACE/IMAGE_NAME
> Digest: sha256:b3d3e366b55f9a54599220198b3db5da8f53592acbbb7dc7e4e9878762fc5344
> Status: Downloaded newer image for ghcr.io/NAMESPACE/IMAGE_NAME:latest
> ghcr.io/NAMESPACE/IMAGE_NAME:latest
```

Replace `NAMESPACE` with the name of the personal account or organization to which an image scope is assigned.

## Create container images

This example compiles the `hello_docker` image:

```shell
docker build -t hello_docker .
```

## Label container images

1. Find the ID for the Docker image you want to tag.

   ```shell
   $ docker images
   > REPOSITORY TAG IMAGE ID CREATED SIZE
   > ghcr.io/my-org/hello_docker latest 38f737a91f39 47 hours ago 91.7MB
   > hello-world latest fce289e99eb9 16 months ago 1.84kB
   ```

2. Label your Docker image using the image ID and the name you want to give it, as well as the destination where it will be hosted.

   ```shell
   docker tag 38f737a91f39 ghcr.io/NAMESPACE/NEW_IMAGE_NAME:latest
   ```

Replace `NAMESPACE` with the name of the personal account or organization to which you wish to assign an image scope.

## Container image labeling

You can use predefined annotation keys to add metadata, including a description, license, and source repository, to the container image. The values for the supported keys will appear on the image's package page.

For most images, you can use Docker tags to add annotation keys. For more information, see [LABEL](https://docs.docker.com/engine/reference/builder/#label) in the official Docker documentation and [Predefined annotation keys](https://github.com/opencontainers/image-spec/blob/main/annotations.md#pre-defined-annotation-keys) in the `opencontainers/image-spec` repository.

For multi-arch images, you can add a description by adding the appropriate annotation key to the `annotations` field in the image manifest. For more information, see [Adding a description to multi-arch images](#adding-a-description-to-multi-arch-images).

The following tags are supported in Container registry.

| Key | Description |
| -------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `org.opencontainers.image.source` | URL of the repository associated with the package. For more information, see [Connecting a repository to a package](/es/packages/learn-github-packages/connecting-a-repository-to-a-package#connecting-a-repository-to-a-container-image-using-the-command-line). |
| `org.opencontainers.image.description` | A text-only description limited to 512 characters. This description will appear on the package page, below the package name. |
| `org.opencontainers.image.licenses` | An SPDX license identifier, such as "MIT", limited to 256 characters. The license will appear on the package page, in the "Details" sidebar. For more information, see [List of SPDX licenses](https://spdx.org/licenses/).

To add a key as a Docker label, it's recommended to use the `LABEL` instruction in your `Dockerfile`. For example, if you are the user `octocat` and you own `my-repo` and the image is distributed under the terms of the MIT license, you would add the following lines to your `Dockerfile`:

```dockerfile
LABEL org.opencontainers.image.source=https://github.com/octocat/my-repo
LABEL org.opencontainers.image.description="My container image"
LABEL org.opencontainers.image.licenses=MIT
```

> \[!NOTE]
If you publish a package linked to a repository, the package automatically inherits the access permissions of the linked repository, and GitHub Actions workflows in the linked repository automatically gain access to the package, unless your organization has disabled automatic inheritance of access permissions. For more information, see [Configure package visibility and access control](/es/packages/learn-github-packages/configuring-a-packages-access-control-and-visibility#about-inheritance-of-access-permissions).

Alternatively, you can add tags to an image at build time using the `docker build` command.

```shell
$ docker build \
 --label "org.opencontainers.image.source=https://github.com/octocat/my-repo" \
 --label "org.opencontainers.image.description=My container image" \
 --label "org.opencontainers.image.licenses=MIT"
```

### Adding a description to images of various arches

A multi-arc image is an image that supports multiple architectures. It works by referencing a list of images, each of which supports a different architecture, within a single manifest.

The description that appears on the package page for a multi-arc image is obtained from the `annotations` field in the image manifest. Similar to Docker tags, annotations provide a way to associate metadata with an image and support predefined annotation keys. For more information, see [Annotations](https://github.com/opencontainers/image-spec/blob/main/annotations.md) in the `opencontainers/image-spec` repository.

To provide a description for a multi-arc image, set a value for the `org.opencontainers.image.description` key in the `annotations` manifest field, as shown below.

```json
"annotations": {
  "org.opencontainers.image.description": "My multi-arch image"
}
```

For example, the next step in the GitHub Actions workflow compiles and inserts a multi-arc image. The `outputs` parameter sets the image description.

```yaml
# This workflow uses actions that GitHub does not certify.
These are provided and governed by third-party entities.
# Terms of service, privacy policies, and support documentation
# online.

- name: Build and push Docker image
  uses: docker/build-push-action@f2a1d5e99d037542a71f64918e516c093c6f3fc4
  with:
    context: .
    file: ./Dockerfile
    platforms: ${{ matrix.platforms }}
    push: true
    outputs: type=image,name=target,annotation-index.org.opencontainers.image.description=My multi-arch image
```

## Troubleshooting

* Container registries have a size limit of 10 GB for each layer.
* Container registries have a 10-minute expiration time limit for uploads.
