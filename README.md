# MatchSync build

CI build repo for the private MatchSync Android app. The workflow checks
out the private source with a token secret, builds a signed release APK,
and uploads it as a workflow artifact. No app source lives in this repo.
