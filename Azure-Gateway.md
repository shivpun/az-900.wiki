[VPN Gateway](https://docs.microsoft.com/en-us/azure/vpn-gateway/vpn-gateway-about-vpngateways)
***
1. send encrypted traffic between an Azure virtual network and an on-premises location over the public Internet.
2. Each `virtual network` can only have one _**`virtual network gateway`**_ of each type. <br/>
The available values for -GatewayType are: <br/>
> 1. Vpn
> 2. ExpressRoute
3. A virtual network gateway is composed of two or more VMs that are deployed to a specific subnet you create called the _**`Gateway Subnet`**_. It is used for routing the traffic from one network to another network.
4. Gateway SKUs by feature set: <br/>
**`Basic`**
> 1. Route-based VPN or (Dynamic Routing): 10 tunnels for S2S/connections; <br/> 
> 2. Policy-based VPN or (Static Routing): (IKEv1): 1 S2S/connection tunnel;

In the following tables:
1. > SA = Security Association
1. > IKE Phase 1 is also called "Main Mode"
1. > IKE Phase 2 is also called "Quick Mode" <br/>
5. VPN Gateway can be used to connect different **Azure Subscriptions**.
6. VPN Gateway as Active-Active without additional cost.

[VPN Gateway design](https://docs.microsoft.com/en-us/azure/vpn-gateway/design)
***

