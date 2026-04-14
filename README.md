# Gemma 4 E4B (OpenShift AI)

| Key | Value |
|-----|-------|
| **Weights** | [`google/gemma-4-E4B-it`](https://huggingface.co/google/gemma-4-E4B-it) → `storageUri` in `manifests/inferenceservice.yaml` |
| **Runtime** | `registry.redhat.io/rhaii-preview/vllm-cuda-rhel9:gemma4` |
| **OpenAI `model`** | `gemma4-e4b` |

**Prereqs:** OpenShift AI (KServe), GPU node + hardware profile, pull from `registry.redhat.io`, egress to `huggingface.co` and `cdn-lfs.huggingface.co`.

**Deploy**

1. `oc new-project gemma4` — or change `namespace` in `manifests/kustomization.yaml`.
2. Set `token` in `manifests/huggingface-secret.yaml`.
3. In `manifests/inferenceservice.yaml`, set **`opendatahub.io/hardware-profile-name`** / **`opendatahub.io/hardware-profile-namespace`** to your profile (defaults: `nvidia`, `redhat-ods-applications`).
4. `oc apply -k manifests/`

**Call the API:** `oc get route -n gemma4` for the HTTPS URL; POST OpenAI-style JSON (e.g. chat completions) with `"model":"gemma4-e4b"`. **Auth:** the manifests create Secret **`gemma4-e4b-sa`** `oc get secret gemma4-e4b-sa -n gemma4 -o jsonpath='{.data.token}' | base64 -d`


**Other checkpoints:** change `storageUri` and the matching `--served-model-name` in `manifests/servingruntime.yaml`; use a profile with enough VRAM for the weights.
