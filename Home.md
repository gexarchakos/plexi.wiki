### __plexi__: IEEE802.15.4e-TSCH network management entity

Exarchakos, G., Oztelcan, I., Sarakiotis, D., Liotta, A. "plexi: Adaptive re-scheduling web service of time synchronized low-power wireless networks", 2016, JNCA, Elsevier [in press]  - [cfp](http://www.journals.elsevier.com/journal-of-network-and-computer-applications/call-for-papers/special-issue-on-engineering-future-interoperable-and-open-i) - [preprint](https://george.autonomic-networks.ele.tue.nl/files/plexi.jnca.elsevier.camera.pdf)
***
_plexi_ is a restful web service API for monitoring and scheduling IEEE802.15.4e network resources hiding the complexity of schedule deployment and modification. The aim of the project is to enable applications configure and trigger at runtime new schedules of data transmissions after monitoring the network's performance. Re-scheduling TSCH networks to fulfill the expectations of one or more applications implies the network resources are continuously monitored and communication links created, moved, deleted over time.

For interoperability and scheduling purposes, _plexi_ exposes TSCH network resources e.g. communication channels and timeslots via a restful web interface for low power devices known as CoAP. For monitoring, _plexi_ captures the L2 and L3 network topology as well as the L2 schedule configuration and the performance metrics per link per node such as the number of retransmissions, packet delivery ratio, link quality indicator and received signal strength. _plexi_ consists of two parts:

* **network management entity**: NME is an API provided to either external schedulers or applications - [api docs](https://george.autonomic-networks.ele.tue.nl/api/plexi/nme") - [tutorials](#)
* **device plexi interface**: device CoAP interface to monitor the links and modify their schedule -  [source code](https://github.com/gexarchakos/contiki/tree/plexi/apps/plexi) - [api docs](https://george.autonomic-networks.ele.tue.nl/api/plexi/node/contiki) - [tutorials](#)
