## Contents
*  [General](Packages#general)
    *  [Preparing for build](Packages#preparing)
    *  [Cheat sheet](Packages#cheatsheet)
*  [Packages](Packages#start)
    *  [Bankroller core](Packages#bankroller-core)
        * [Deploying](Packages#bankroller-core-deploy)
    *  [Bankroller client](Packages#bankroller-client)
       *  [Deploying](Packages#bankroller-client-deploy)
    *  [DC Protocol](Packages#dc-protocol)
        *  [Deploying](Packages#dc-protocol-deploy)

<a name="general"></a>
## General information
Packages are stored at `/root/package` folders. Almost all of them are running in `docker-containers`. 

<a name="preparing"></a>
### Preparing for build

First of all you should have all the things installed/configured from [this](Server-configuration#deps) page.

Then you should install all the dependencies for our packages:
```bash
lerna bootstrap
```

When you got it installed you can build all packages from our [repository](https://github.com/daocasino/dc-monorepo).

To build all of them go to repository's root folder and run:
```bash
yarn build
```

To build specific one go to its folder (`packages/package`). As well as building all the packages you should run:

```bash
yarn build
```

There are some cheats to it:

<a name="cheatsheet"></a>

### Cheat sheet

Here you can get all the neccessary things at our server.

[+] Show logs by package name
```bash
showlogs package
```
[+] Run stopped container
```bash
rund package
```
[+] Restart running container
```bash
restartd package
```
[+] Stop running container
```bash
stopd package
```

<a name="start"></a>
## Packages

<a name="bankroller-core"></a>
### Bankroller Core

This packages are stored at `/root/bankroller-core` and `/root/bankroller-core-monorepo` at our `stage` server. One version is from [splitted repostitory](https://github.com/daocasino/bankroller-core). Another one is from [monorepo](https://github.com/daocasino/dc-monorepo/pacakges/bankroller-core).

To build this containers localy you need just to run this from root folder repository you've cloned and have [all the dependencies built and installed](Packages#preparing).

Monorepo:
```bash
sh ./packages/bankroller-core/docker_build_bankroller.sh
```

Splitted one:
```bash
sh docker_build_bankroller.sh
```

<a name="bankroller-core-deploy"></a>
#### How to deploy bankroller-core to stage server

First of all you should be registered in `gitlab` and be a `DaoCasino` team member.
Next step is to run deploy script (`deploy bankroller`) in [CI](https://gitlab.com/daocasino/dc-monorepo/pipelines) after success build.

![](deploy.png)

After success deploy you can check whether it updated correctly or not at `bankrollers.stage.dao.casino`. There you should enter the `Platform_ID` of your bankroller (in our case - `DC_CloudPlatform`).

Then you'll see the following:

![](bankrollers.png)

`NB` Some of bankrollers can be found a little later.



<a name="dc-protocol"></a>
### DC Protocol

This package is stored at `/root/dc-protocol` at our `stage` server. The version is from only [monorepo](https://github.com/daocasino/dc-monorepo/pacakges/dc-protocol).

To build this containers localy you need just to run this from `packages/dc-protocol` folder of monorepo you've cloned and have [all the dependencies built and installed](Packages#preparing).

```bash
sh docker_build.sh
```

If it builds correctly you'll see the following:

![](dc-protocol.png)

You can test its `api` at `https://testrpc.stage.dao.casino`.

<a name="dc-protocol-deploy"></a>

#### How to deploy dc protocol to stage server
As well as [bankroller core](Packages#bankroller-core-deploy) it is deployable from [gitlab](https://gitlab.com/daocasino/dc-monorepo/pipelines).

<a name="bankroller-client"></a>
### Bankroller client

This package is stored at `/root/bankroller-client-react` at our `stage` server. The version is from only [monorepo](https://github.com/daocasino/dc-monorepo/pacakges/bankroller-client-react).

To build this containers localy you need just to run this from root folder repository you've cloned and have [all the dependencies built and installed](Packages#preparing).

```bash
docker build -f packages/bankroller-client-react/Dockerfile -t bankroller-client-react .
```
<a name="bankroller-client-deploy"></a>
#### How to deploy bankroller client to stage server
As well as [bankroller core](Packages#bankroller-core-deploy) it is deployable from [gitlab](https://gitlab.com/daocasino/dc-monorepo/pipelines).

