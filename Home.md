## Welcome to the Edge-computing-for-IoT wiki!

### Abstract
This report includes an Introduction to Edge Computing, Edge Computing architecture, Implementing Edge computing and its integration with IoT. This report is also aimed at extending Edge computing for IoT in automotive systems. Short Latency in an an IoT network in automobile systems is important as it deals with a lot of safety elements, so handling latency using Edge computing is also explored in this report.

### Introduction
In general IoT systems collect the data from sensors and sends it to a centralized server where computation takes place and the results are sent back to the system based on which the system reacts or changes its output. This is the conventional cloud computing methodology. With the increase in networking and IoT devices there is a lot of traffic in the network. This results in network latencies which can prove fatal in time and safety critical IoT systems such as automotive systems where real time data processing is needed to evaluate safety critical elements.

Edge Computing can be a solution to this problem. Edge computing aims at performing data computation or storage near the end users also known as the "edge"[1]. It has come up as a new example or pattern to solve IoT needs especially reducing network traffic for time critical events in IoT. Edge computing can "offload" the data computation stress away from the data center which naturally reduces the network latency. 

### Internet of Things (IoT) Architecture

IoT has three types of communication between its devices[1].
1.  Machine to Machine communication: Devices which exchange information within itself in a network comes under this model. This model is usually seen in home automation IoT systems.

2.  Machine to cloud communication: IoT devices make use of a cloud service provider for computation and storage as the IoT device has limitation in its computational ability.

3.  Machine to Gateway communication: There is an intermediate layer between the device and cloud. This application layer provides security checks or also aids in some data translational algorithms[1]. This layer will be helpful because it does some of the computational task and reduces the power consumption of the IoT devices.

### Edge Computing Architecture

Edge computing can be considered in the following three aspects[1].

1. Front End: Sensors and actuators in the IoT network are considered as the front end. Computation in this end can provide real time service but it has storage and computational limitations.

2. Near End: PC, Laptops, Routers are considered in this end. They will have better computational and storage capacity. In edge computing this is the best preferred end as only with a short latency delay most of the computational task can be achieved.

3. Far End: Cloud service providers form up this end. They have large computational capabilities but network latency is compromised.

### Edge Computing Implementation

Two models have been defined in this domain

1. Hierarchical model[2]: The edge servers can be at different distances from the users, therefore a hierarchical model can describe the network structure of edge computing where distance and resources are defined in the form of hierarchy.

2. Software Defined Model[3]: This model introduces us to the concept of Software Defined Networking (SDN). Using SDN the edge computing network can be managed and administered. It integrates Software defined systems and Mobile Edge computing (MEC) systems which further enables IoT deployment. MEC is considered as the Near end servers in edge computing that is near to the end users.

### Integration of Edge computing and IoT

The characteristics of Edge computing and IoT are very similar. In IoT requirement for response time being faster precedes the need for high computational capacity. Edge computing provides reasonable computational power and storage and with the edge nodes being closer to the end user it is best suited for IoT. IoT has edge devices distributed in different location which edge computing can also benefit from by extending it to this dynamic edge node devices. IoT devices with residual computational power can be considered as edge node devices.


### Handling Latency in Edge computing

Computational and Transmission latency are the two types of latency that needs to be considered. Computational latency depends on the system in which the data processing takes place and transmission latency depends on the speed of the network and how much congestion is there in the network.

Liu et al in their scheduling algorithm [4]"Delay-optimal computation task scheduling for mobile-edge computing systems" has come up with a way to decide whether the task can be computed in the end device locally or whether it should be offloaded to a cloud computing service. This will help in reducing the average delay of the task.

### Edge computing in automotive systems.

Automotive systems can better perform by benefitting from IoT technology. The concept of autonomous driving involves real time processing not only between inbuilt sensors but also between other vehicles. When the word real time is introduced it needs short latency. Edge computing can be used to enhance these systems.
Sasaki et al. in [5]"Vehicle control system coordinated between cloud and mobile edge computing" has proposed a way to share states between cloud and edge servers for resources. Lin et al in their paper [6]"A real-time en-route route guidance decision scheme for transportation-based cyberphysical systems" used edge computing to process real time data to enhance information on traffic congestion andd finding a better optimal route.

### Conclusion

Edge computing can be used in time based systems to process real time data with short latencies to provide dynamic results. Automotive systems can also benefit from edge computing.


***

### References:

[1] W. Yu et al., "A Survey on the Edge Computing for the Internet of Things," in IEEE Access, vol. 6, pp. 6900-6919, 2018, doi: 10.1109/ACCESS.2017.2778504.

[2] Y. Jararweh, A. Doulat, O. AlQudah, E. Ahmed, M. Al-Ayyoub and E. Benkhelifa, "The future of mobile cloud computing: Integrating cloudlets and mobile edge computing", Proc. 23rd Int. Conf. Telecommun. (ICT), pp. 1-5, May 2016.

[3] Y. Jararweh, A. Doulat, A. Darabseh, M. Alsmirat, M. Al-Ayyoub and E. Benkhelifa, "SDMEC: Software defined system for mobile edge computing", Proc. IEEE Int. Conf. Cloud Eng. Workshop (IC2EW), pp. 88-93, Apr. 2016.

[4] J. Liu, Y. Mao, J. Zhang and K. B. Letaief, "Delay-optimal computation task scheduling for mobile-edge computing systems", Proc. IEEE Int. Symp. Inf. Theory (ISIT), pp. 1451-1455, Jun. 2016.

[5] K. Sasaki, N. Suzuki, S. Makido and A. Nakao, "Vehicle control system coordinated between cloud and mobile edge computing", Proc. 55th Annu. Conf. Soc. Instrum. Control Eng. Jpn. (SICE), pp. 1122-1127, Sep. 2016.

[6] J. Lin, W. Yu, X. Yang, Q. Yang, X. Fu and W. Zhao, "A real-time en-route route guidance decision scheme for transportation-based cyberphysical systems", IEEE Trans. Veh. Technol., vol. 66, no. 3, pp. 2551-2566, Mar. 2017.
