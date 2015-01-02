## Introduction  
In networking and saving in general bytes is used to save or send data. 
Every data type in a computer is built up of bits, an byte is the simplest or shortest byte repersentation including 8 bits.  
MarineStandalone includes the binary package made by Fozie to help serialize data to byte form.
But there is many types of ways of saving all having their own benefits.  
## Interfaces
### ByteOutput  
Interface for writing objects to an binary storage.
### ByteOutput  
Interface for reading objects from an binary storage.
### StoredReader
Indicates that the storage will not remove the bytes when they have been read.
### Byteable
Indicates thet the entire storage can be disposed as a single array of bytes
## Main storages:
### ByteList (Implements ByteOutput,ByteInput, StoredReader and Byteable)
An storage that is dynamic and stores the data in an list of bytes.
Should be used when a you want to create a byte message(packet)
### ByteArrayList (Implements ByteOutput,ByteInput, StoredReader and Byteable)
An extenstion of ArrayList, but includes all interfaces
### ByteArray (Implements ByteOutput, StoredReader and Byteable)
An readable but static array of bytes, includes a integer for reading position.
This is the most cpu friendly way, and should be used when wanted to read somthing without removing it or change it.
### ByteQueue (Implements ByteOutput,ByteInput, and Byteable)
Respersent the data with an LinkedList.
This is the most memory friendly way.
WARNING this will remove the bytes when they are read.