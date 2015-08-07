#Welcome to the Network_Topology wiki!
 
Network_Topology is a tool to help you create a working network of Virtual Machines with minimum fuss and effort and minimum package installation. All you need to do is run the main script with the 'create' argument and you're done!

##Installation and Usage

To install this tool just clone this git repository like this:
    
    git clone https://github.com/Pathangi-Jatinshravan/Network_Topology.git

To get started just edit the config file 'conf/config.json' (after you cd to the project's directory).
Then to get a list of options with which you can run the tool, just hit

    ./nw_topo.py --help

to get a list of valid arguments to the main script 'nw_topo.py'.

##What happens behind the scenes

When you hit 'nw_topo.py create', this is what happens:

1) The bridge type you specified in the config file is created. This bridge acts as a virtual switch to connect the virtual machines according to the connections you have specified in the config.json file. The 
number of bridges created is the number of connections in the config file, along with two other bridges, the management and the dummy bridges.

2) Virtual NICs are connected on the host machine representing these bridges. For example vnet0 on the host might be connected to the management bridge and so on.

3)The virtual machines you specified in the config file are created.

3) 'Physical' NICs are created on the Virtual Machines are created and they are connected to the virtual interface on the host machine, which is connected to the bridge.

For example, eth0 on a VM might be connected to the management bridge through the virtual interface on the host and so on.

When you want two VMs connected by specifying this connection in the config file, for example if you wish to connect VM1 and VM2 and call this connection conn1:

1) A bridge is created with the name 'conn1' and a virtual NIC on the host connects to it, say vnetX.

2)Physical NICs are created on the Virtual Machines VM1 and VM2 (let's say eth0 on both) and are connected to the bridge conn1 through the virtual interface on the host machine. Now for VM1 and VM2 to communicate you need to assign IP addresses to the eth0 interfaces on both VMs. 