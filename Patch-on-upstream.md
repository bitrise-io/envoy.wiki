We use this patch on top of upstream:

```patch
From c38642f20cb83ccbe5bb703ffe287f77c195adcc Mon Sep 17 00:00:00 2001
From: ramil-bitrise <ramil.ianbulatov@bitrise.io>
Date: Wed, 29 Jan 2025 10:30:18 +0100
Subject: [PATCH] build with bitrise rbe

---
 .bazelrc  | 6 ++++++
 WORKSPACE | 2 +-
 2 files changed, 7 insertions(+), 1 deletion(-)

diff --git a/.bazelrc b/.bazelrc
index 16f390a48ad28..732dc92955ba4 100644
--- a/.bazelrc
+++ b/.bazelrc
@@ -505,6 +505,12 @@ common:ci --noshow_loading_progress
 common:ci --test_output=errors
 
 
+build:remote_bitrise --jobs=100
+build:remote_bitrise --remote_download_minimal
+build:remote_bitrise --noremote_upload_local_results
+build:remote_bitrise --disk_cache=
+build:remote_bitrise --experimental_remote_cache_async
+
 #############################################################################
 # debug: Various Bazel debugging flags
 #############################################################################
diff --git a/WORKSPACE b/WORKSPACE
index 885864c985fb3..ade138a808d0e 100644
--- a/WORKSPACE
+++ b/WORKSPACE
@@ -18,7 +18,7 @@ envoy_bazel_dependencies()
 
 load("//bazel:repositories_extra.bzl", "envoy_dependencies_extra")
 
-envoy_dependencies_extra()
+envoy_dependencies_extra(ignore_root_user_error=True)
 
 load("//bazel:python_dependencies.bzl", "envoy_python_dependencies")
 

```