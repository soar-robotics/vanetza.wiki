
# Getting Started on Vanetza
## Building Socktap
_socktap_ is an example application demonstrating API usage of Vanetza libraries. You need to enable the CMake option `BUILD_SOCKTAP` so _socktap_ will be built at all. 
After the steps of vanetza installation , type in the _build_ directory:

    $ cmake −D BUILD SOCKTAP=ON . .
    $ make

Now, you should have the executable _socktap_ under the _"vanetza/bin/"_.
 
There are two build options: 

 - First, the option `SOCKTAP_WITH_COHDA_LLC` enables the link-layer variant for operation on Cohda V2X devices. This option usually makes only sense if you are cross-compiling _socktap_ for a Cohda device.
 - If CMake finds _gpsd_ on your system, the option `SOCKTAP_WITH_GPSD` is enabled by default. The integration of GPS receivers depends on this option. If this option is disabled, you can only configure static positions with _socktap_.

## Running Applications

You can choose from three simple example V2X applications to run with _socktap_ via the `--applications` argument:

 -   _ca_  sends Cooperative Awareness Messages (CAM)
 -   _hello_  sends simple BTP-B message with the binary payload  `0xc0ffee`
 -   _benchmark_  counts the number of any received messages and prints the current message rate once per second
 
To see the allowed options of socktap, type:

    $./socktap --help
[[https://github.com/soar-robotics/vanetza/blob/master/wiki/help.png]]

For example;
If you want to send cam messages, run the _ca_ applicaiton in two terminal, you can type in the
first terminal:

    $./socktap -a ca -l ethernet -i lo --mac-address 00:00:00:00:00:11

 second terminal:
 

    $./socktap -a ca -l ethernet -i lo --mac-address 00:00:00:00:00:22

Then, these two terminals can communicate each other. See here we denote a mac address for each application with `--mac-address`, because the router drops incoming packets with matching mac addresses (00:00:00:00:00:00 as default).

With `--print-rx-cam` and `--print-tx-cam` options you can see received and generated cam messages, respectively.

[[https://github.com/soar-robotics/vanetza/blob/master/wiki/received.png]]
[[https://github.com/soar-robotics/vanetza/blob/master/wiki/generated.png]]