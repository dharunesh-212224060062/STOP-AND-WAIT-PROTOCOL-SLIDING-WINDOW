# STOP-AND-WAIT-PROTOCOL-SLIDING-WINDOW
# AIM 
To create and monitor the stop and wait protocol using NS2 software 

# EQUIPMENTS REQUIRED
   1. PC system with i3 processor
   2. NS2 software

# PROCEDURE
1. Open the ns2 software and start to type the code.
2. check the code several times before run the program.
3. check the program flow and connectivity.
4. Run the program to get the final output.
5. Check and verify the final output.

# PROGRAM
```

set ns [new Simulator]
set namfile [open out.nam w]
Sns namtrace-all Snamfile
proc finish {}
global ns namfile
$ns flush-trace close Snamfile exec nam out.nam & exit 0
set no [Sns node]
set n1 [$ns node]
set n2 [$ns node]
set n3 [Sns node]
Sns duplex-link Sn0 Sn1 2Mb 200ms DropTail
Sns duplex-link $n1 Sn2 2Mb 10ms DropTail
Sns duplex-link $n2 Sn3 2Mb 10ms DropTail
Sns queue-limit $n0 $n1 15
set tep [new Agent/TCP]
Stepset window_1
Step set maxcwnd_1
Sns attach-agent Sno Step
set sink [new Agent/TCPSink]
set sink [new Agent/TCPSink]
Sns attach-agent Sn1 Ssink
$ns connect Step Ssink
set ftp [new Application/FTP]
$ftp attach-agent $tep
Sns add-agent-trace Step tep
#Sns moniter-agent-trace Step
Step tracevar cwnd_
Sns at 0.1 "Sftp start"
Sns at 3.0 "$ns detach-agent $n0 $tcp; $ns detach-agent $n1 Ssink"
$ns at 3.5 "finish"
$ns at 0.0 "$ns trace-annotate \"Stop and Wait with normal operation\""
Sns at 0.05 "$ns trace-annotate \"FTP starts at 0.1\""
Sns at 0.11 "$ns trace-annotate \"Send Packet 0\""
Sns at 0.35 "$ns trace-annotate \"Receive Ack_0\""
$ns at 0.56 "$ns trace-annotate \"Send Packet 1\""
Sns at 0.79 "$ns trace-annotate \"Receive Ack 1\""
$ns at 0.99 "$ns trace-annotate \"Send Packet 2""
Sns at 1.23 "$ns trace-annotate \"Receive Ack 2\""
Sns at 1.43 "$ns trace-annotate \"Send Packet_3\"
$ns at 1.67 "$ns trace-annotate \"Receive Ack_3\""
Sns at 1.88 "$ns trace-annotate \"Send Packet_4\""
$ns at 2.11 "$ns trace-annotate \"Receive Ack_4\""
$ns at 2.32 "$ns trace-annotate \"Send Packet_5\""
$ns at 2.55 "$ns trace-annotate \"Receive Ack_5\""
$ns at 2.75 "$ns trace-annotate \"Send Packet_6\""
Sns at 2.99 "$ns trace-annotate \"Receive Ack_6\""
Sns at 3.1 "Sns trace-annotate \"FTP stops\""
$ns at 0.0 "$n0 label Sender"
$ns at 0.0 "Sn1 label Receiver"
$ns run
```

# OUTPUT

<img width="1600" height="999" alt="image" src="https://github.com/user-attachments/assets/e31fca63-455c-48d6-9833-9c0413379705" />

# RESULT 

The execution of stop and wait protocol is done successfully.
