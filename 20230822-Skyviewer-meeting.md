# 2023/08/22 Skyviewer meeting notes

We need to refactor the 

- data storage,
- deployment, and
- landing page on the project website 

to support access control for public and private Skyviewer data.

## Landing page

The public webpage at https://skyviewer.ncsa.illinois.edu/ will target public visitors as advertising and documentation about the Skyviewer project. Links to the public maps will be listed either directly on the landing page or under `/public` accessed by a big shiny button. We will add a link/button to `/private` (probably at the top right in the nav menu) where links to maps and access-controlled resources will be displayed. The page at path `/private` will not itself be private.

## HiPS maps

HiPS maps are defined by folders located under Taiga directory:

```
taiga-nfs.ncsa.illinois.edu:/taiga/ncsa/radiant/bbfl/data-taiga/skyviewer/archive/hips/
```

We will move HiPS maps one level down the hierarchy under `public` and `private`:

```
taiga-nfs.ncsa.illinois.edu:/taiga/ncsa/radiant/bbfl/data-taiga/skyviewer/archive/hips/{public,private}/
```

Single Access control group for private data

[root@spt3g-worker-01 ~]# ls -l /mnt/bbfl/data-taiga/skyviewer/archive/hips/

# Public HiPS maps

- SPTPOL_SZ_090GHz_HiPS
- SPTPOL_SZ_150GHz_HiPS
- DES-DR2
- DECaPS-DR2
- sz_test-HiPSCat

# Private HiPS maps

- delveNGC55HiPS
- NGC55_tiles_input
- SPT_galactic_coadd_090GHz_HiPS
- SPT_galactic_coadd_150GHz_HiPS
- SPT_galactic_coadd_220GHz_HiPS
- SPT_wide-2020_090GHz_HiPS
- SPT_wide-2020_150GHz_HiPS
- SPT_wide-2020_220GHz_HiPS
- SPT_winter2020_090GHz_HiPS
- SPT_winter2020_150GHz_HiPS
- SPT_winter2020_220GHz_HiPS
- SPT_winter_coadd_090GHz_HiPS
- SPT_winter_coadd_150GHz_HiPS
- SPT_winter_coadd_220GHz_HiPS
- SPT_winter_low_ell_090GHz_HiPS


## Deployment

We will refactor the deployment to deploy two instances of the Skyviewer: public and private.

The public instance will:

- mount `.../hips/public` via NFS
- specify the ingress base path `public/map`
- exclude the `middlewares` spec from the IngressRoute definition

1. Add two new top-level mappings `skyviewerpublic` and `skyviewerprivate` in `apps/spt3g/values.yaml`, overriding the relevant parameters found in `skyviewer`.
2. Duplicate `apps/spt3g/templates/skyviewer.yaml` ArgoCD Application manifest and modify the two copies to deploy the two Skyviewer instances with app names `skyviewer-public` and `skyviewer-private`.

# Activity log

## 2023/08/23

- As of [this commit](https://gitlab.com/spt3g/kubernetes/-/commit/c32cd3728f287072e3d28517db975f971a3fa1a4), there are now two instances of Skyviewer running: public and private. The root of the map views are
  - https://skyviewer.ncsa.illinois.edu/map/public
  - https://skyviewer.ncsa.illinois.edu/map/private
  where the main view is at https://skyviewer.ncsa.illinois.edu/map/public/main