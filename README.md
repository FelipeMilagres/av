node -e "const l=require('./package-lock.json'); for (const [k,v] of Object.entries(l.packages||{})) if (k.endsWith('node_modules/chalk') || v.version==='5.6.2') console.log({path:k,version:v.version,resolved:v.resolved})"


npm view chalk@5.6.2 dist.tarball --registry=https://registry.npmjs.org/