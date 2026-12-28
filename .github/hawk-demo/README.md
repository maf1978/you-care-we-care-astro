# you-care-we-care-astro · Hawk Guru demo

[English](https://hswf-you-care-we-care-demo.marcos-ferrero001.workers.dev/) · [Español](https://hswf-you-care-we-care-demo.marcos-ferrero001.workers.dev/es/)

Isolated demo sources for Cloudflare Workers. Site files, SEO and the normal build are unchanged. Use Node 22.12+ and Git. Run from a fresh full clone named you-care-we-care-astro. Choose an empty sibling directory for the build.

~~~sh
mkdir ../preview-you-care-we-care
git clone --no-hardlinks . ../preview-you-care-we-care/trees
cd ../preview-you-care-we-care/trees
git checkout --detach 33ef4eb95cf52bc509a1ebcab3d5336f604df922
git apply ../../you-care-we-care-astro/.github/hawk-demo/changes.patch
npm ci && npm run build:demo
cd ..
~~~

Output from the preview directory is trees/dist. Only the isolated demo Worker is intended to receive it. Keep noindex and Hawk Guru routing out of production.
