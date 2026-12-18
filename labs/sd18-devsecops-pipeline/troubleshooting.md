# Troubleshooting · SD18 · DevSecOps: The Next Step in a Secure Pipeline

Common problems when this design is built, with the usual cause and fix.

## Developers bypass the pipeline.

- **Likely cause:** Manual deploy path still exists.
- **Fix:** Remove direct deploy rights and require pipeline deploys.

## Scanner blocks every build.

- **Likely cause:** Old unfixable findings counted as new.
- **Fix:** Baseline existing findings and block new critical ones.

## Unsigned image runs in production.

- **Likely cause:** Verification not enforced at the cluster.
- **Fix:** Enforce admission policy that requires valid signatures.

