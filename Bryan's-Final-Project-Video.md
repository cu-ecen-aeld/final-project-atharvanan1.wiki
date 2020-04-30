# Overview

This page provide's an overview of Bryan Cisneros' contribution to the AESD Final Project.

# Video Outline

Watch the [demo video](https://drive.google.com/open?id=1QxaeuAhTF5zIwfIE_BYFbdJY7nZUJcOw)

The video demonstrates:
* Azure portal - IoT Hub and IoT Edge
* Azure IoT Edge device
* Sending a message to the cloud
* Qt gui
* Building in Yocto

## Challenges

My most difficult challenge when implementing this project were:
* **Building the Azure IoT SDK in Yocto.** This took a lot of time, a lot of researching online and learning about Yocto, and a lot of help from Atharva and Dan.
* **Integrating everything into one application.** I had to build c and c++ together, then build everything with cmake, then build it all it Yocto.

## Lessons Learned
The most important topics I learned from this project were:
* **Building with Yocto.** I learned quite a bit about how Yocto works, how to add recipes/layers, how to set up dependencies, etc.
* **Creating a gui with Qt.** I didn't have much time to focus on Qt, but I was at least introduced to how it works and its potential to create guis.
* **Using remote servers for builds.** Atharva introduced me to Linode, so I learned how to use that for my Yocto builds. It significantly reduced the build times compared to building on my own machine, while at the same time freeing up resources on my machine for other tasks.
* **Start potential blockers early.** I starting trying to build the Azure IoT SDK in Yocto early in the project, and it turned out to be a lot more work than I expected. Thankfully I had started it early enough that we had time to resolve all of the (many) issues. If I hadn't started this early, there is no way we would have gotten it to work at the end.
* **When you're stuck, get other people to look at the problem.** This helped me finally figure out how to build the SDK mentioned above. I originally started working on building the SDK, but at some point I got stuck, so I asked Atharva to try for a while. We went back and forth a few times (as well as consulting Dan at times), and it was this interaction that helped us incrementally work through each issue to finally reach a solution.