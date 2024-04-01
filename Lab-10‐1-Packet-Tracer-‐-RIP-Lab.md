In this lab we learned how to configure and use RIP route v2. We started with a pre-made network and routed everything using rip route instead of static route. I like this a lot more due to the fact that it is a lot less manual work therefore it takes less time to complete. Commands that were important that were used in this lab is that `config` `show ip route`. I did not have any problems with this lab, the instructions were correct and worked properly. 

Instructions that will be useful in the future. 
Configuring RIP involves 

    Enabling it on the router
    and, declaring which of the directly connected networks should be advertised

Here is the configuration for R2 in our example:

    From "config" mode type:

        router rip

    This will now put you in "router config mode"
    Then specify the version with

        version 2

    And then specify the networks directly connected to Router 2

        network 192.168.30.0

        network 10.10.20.0

    Thats it!

Repeat Step 2 for R1 and R3

    Make sure to update the network statements to specify the correct networks for those routers!

If it is working, all PC's should now be able to ping one another