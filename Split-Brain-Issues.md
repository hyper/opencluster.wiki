## What does 'Split brain' mean?

Split brain is an issue that occurs when communications between nodes or data centres through a [Connector](Connector) is disrupted but the nodes continue to run and process queries from clients.

An example of this would be if you have two data centres.  One in New York, and one in Singapore.  You have connections go in to both data centers depending on the location of your customer.  There is a Connector between the data centers to keep the data in sync.   If communications between New York and Singapore are disrupted, but both locations continue to process data from their respective local connections.  The clusters are now no longer in sync.  When communications is re-established, how do you re-sync the clusters?  It becomes very difficult because both clusters continued on as if the other was lost.

## Impossible to do 'out of the box'

There is no way to do this without your application being aware of the split and handling things in a way that allows a safe merger when connections are re-established.

## Offline mode

One of the most effective ways of mitigating this problem is to ensure that the application can be aware of when the cluster is incomplete.  If it knows that there is an issue, instead of behaving as if nothing is wrong, it actually stores all actions in a seperate location (it could store it in the local cache in a different way).  When the clusters are brought back online and stable, then the cached operations can then be applied properly.

This might mean that some activities in your application are reduced. 

## An example.

You have data centers in New York and Singapore that are kept in sync with a Connector.   Communications are disrupted between them, but they both remain running servicing local requests.   Both clusters go in 'unstable' mode.  The applications become aware that there is an issue.  During this time, new accounts would be created as normal, but their details are not stored in the cluster as normal, but instead the details are noted and stored seperately.  Those new accounts, could even place orders, but the orders are, once again stored in a pending location.   If your system is sufficiently smart enough, the customer would not even know there is anything amiss.  When communications are re-established, all those pending actions would be injected into the system with the proper locks and integrity and synchronicity is maintained.   

This requires a significant amount of development overhead to ensure that there is no impact to your customers.  An alternative, is to detect that an issue has occurred, and go into read-only mode.  Certain actions that do not require making changes to the system would be allowed, but other operations would be disabled until the issue is resolved.

