# Given: 
An Object was deleted by a transport. This transport is lost, is merged in other transports or cannot be used in for further transport.  
Anyway, the result is that the object does not exist anymore and you want to delete the object in depending systems.

# Steps:
1. Create workbench transport
1. Add Object to the transport by adding the object using one of its original transports. You can get a transport number from the version management of system where the object still exists. Otherwise, you can run rswbo040 or check the versioning table VRSD to find a transport.
1. Delete unwanted objects from the transport.
1. Run program ZCCM_TRANSPORT_DELETED_OBJECTS. This will update the transport and create the missing TADIR entries.

