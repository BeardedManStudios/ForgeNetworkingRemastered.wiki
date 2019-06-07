## Installation
<details open>
<summary>Nightly Builds (recommended)</summary>
1) Download the nightly build unitypackage from the <a href="http://www.titomoskito.com/forgenetworking/">builds</a><br>
2) Open the package in Unity<br>
3) Done, you are ready to start working with doc examples<br>
</details>
<br>
<details>
<summary>Unity Package</summary>
1) Download the unitypackage<br>
2) Open the package in Unity<br>
3) Done, you are ready to start working with doc examples<br>
</details>
<br>
<details>
<summary>Git Source Code (Built)</summary>
1) Clone the source<br>
2) Open the `BeardedManStudios/BeardedManStudios.sln`<br>
3) Build it (See note below if you get errors)<br>
4) Open `Forge Networking Remastered Unity` in Unity<br>
5) Right click on `Bearded Man Studios Inc` and export a unity package<br>
6) Follow the steps above listed under `Unity Package:` starting with step #2<br>
<br>

**NOTE:** Sometimes when you try to build from GitHub you will get an error about missing references. To fix this you need to open the Unity project for Forge Networking. Then open any script inside your IDE by double click it. This will force Unity to update the `.csproj` file for the Unity project. After this you can close that instance of the IDE and return to the `BeardedManStudios.sln` and continue back at step 3 above.
</details>
<br>
<details>
<summary>Git Source Code (CS Files)</summary>
1) Clone the source<br>
2) Copy the `ForgeNetworkingRemastered\Forge Networking Remastered Unity\Assets\Bearded Man Studios Inc\` folder into your assets<br>
3) Remove the `Assets\Bearded Man Studios Inc\Plugins\` folder<br>
4) Copy the `ForgeNetworkingRemastered\BeardedManStudios\Source` folder into `Assets\Bearded Man Studios Inc\`<br>
5) Remove the contents of `Assets\Bearded Man Studios Inc\Editor\`, leaving the `Resources\` folder<br>
6) Copy the .cs files from `ForgeNetworkingRemastered\ForgeNetworkingUnityEditor\` into `Assets\Bearded Man Studios Inc\Editor\`<br>
7) Copy the `ForgeNetworkingRemastered\ForgeNetworkingCommon\Templating\` folder into `Assets\Bearded Man Studios Inc\`<br>
<br>

**NOTE:** See [[Script to easily use Forge Networking from sources]] if you prefer an automated process over the instructions shown above.

</details>

## Tutorials
The following is a collection of examples/tutorials to get you up and running with Forge Networking. Our goal with these examples is to help you learn the basics of the engine quickly through guided step by step processes. We do cover more in-depth explanations of the various components of the engine outside of the examples, however, we do suggest going through these examples first before taking a deeper dive into the complexities and extensions of the engine found in other sections of this documentation.

* [Basic Moving Cube Example](basic-moving-cube-example)
* [Basic RPC Example](basic-rpc-example)
* [Basic Instantiation Example](basic-instantiation-example)
* [Jump Start Guide](jump-start-guide)
* Game Lobby Example

## Want to watch some Jumpstart videos?
[![ForgeYoutubeImageLink](http://img.youtube.com/vi/feLUmzaogCk/0.jpg)](https://www.youtube.com/watch?v=feLUmzaogCk&list=PLm1w78-UUlMIi5Vfwy6ckJQIQMHMT-QS5&index=3)