# Overview

This page provide's an overview of Bryan Cisneros' contribution to the AESD Final Project.

# Video Outline

See <TODO: insert link to video>

The video demonstrates:
* Azure portal - IoT Hub and IoT Edge
* Azure IoT Edge device - runtime environment
* Sending a message to the cloud
* Qt gui
* Building in Yocto - meta-iotedge and meta-iot-cloud

## Challenges

My most difficult challenge when implementing this project were:
* **Building the Azure IoT SDK in Yocto.** This took a lot of time, a lot of researching online and learning about Yocto, and a lot of help from Atharva and Dan.
* **Integrating everything into one application.** I had to build c and c++ together, then build everything with cmake, then build it all it Yocto.

## Lessons Learned
The most important topics I learned from this project were:
* **Start potential blockers early.** I starting trying to build the Azure IoT SDK in Yocto early in the project, and it turned out to be a lot more work than I expected. Thankfully I had started it early enough that we had time to resolve all of the (many) issues. If I hadn't started this early, there is no way we would have gotten it to work at the end.
* **When you're stuck, get other people to look at the problem.** This helped me finally figure out how to build the SDK mentioned above. I originally started working on building the SDK, but at some point I got stuck, so I asked Atharva to try for a while. We went back and forth a few times (as well as consulting Dan at times), and it was this interaction that helped us incrementally work through each issue to finally reach a solution.