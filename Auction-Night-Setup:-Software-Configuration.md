Northwest Software recommends that the checkout area be equipped with one complete workstation (computer, laser printer, credit card swiper, and cash box) for every 100 bidders, issuing one bid number per couple, plus one additional workstation for troubleshooting.

Workstations must be networked together for the data to be accessed by all computers in use for checkout. For ease of networking, a peer-to-peer network is recommended. One workstation must be designated as the Auction Night Server and is the only computer where Auction-Tracker is fully installed.

>:bulb: The computer where Auction-Tracker is currently installed and the computer acting as the Auction Night Server must accept USB Flash drives (commonly known as a memory stick or thumb drive). Follow these steps to move the organization's copy of Auction-Tracker to the event:

### On-Site Pre-Event Installation
The computer where Auction-Tracker is currently installed and the computer acting as the Auction Night Server must accept USB Flash drives (commonly known as a memory stick or thumb drive). Follow these steps to move the organization's copy of Auction-Tracker to the event:

1. If installed on a computer network, make sure all users have logged out of Auction-Tracker. If other users are in the application, the data transfer will not process correctly. (Files will be missing as a result!) Next, copy the \Tracker folder from the permanent installation computer to a USB Flash Drive.

1. On the computer designated as the Auction Night Server, insert the Auction-Tracker CD and install the Database Runtime Engine from the Install On Your Office Network option. Follow all on-screen default prompts to complete the installation. (Complete installation instructions can be found in the Guide To Getting Started, accessible from the installation CD.)

1. On the computer designated as the Auction Night Server, insert the Auction-Tracker CD and install Auction-Tracker from the Install On Your Office Network option. Follow all on-screen default prompts to complete the installation. (Complete installation instructions can be found in the Guide To Getting Started, accessible from the installation CD.)

1. With Auction-Tracker and the Database Runtime Engine successfully installed open Windows Explorer and rename the \Tracker folder to \Tracker_Orig. This makes way for replacing the fresh installation with the organization's copy of Auction-Tracker.

1. Next, plug in the USB Flash drive and use Windows Explorer to copy the \Tracker folder to the root of the C Drive.


1. Now share the \Tracker folder and allow full access to all users who connect to the network. Be sure to note the version of the Windows Operating System being used on each computer and follow its instructions for security rights configuration.

1. Modify the tracker.ini file, which is found in \Tracker\Auct-Tr\Bin to reflect the Full Computer Name of the Auction Night Server computer for both the AT6 and CT6 options. Save the file when finished.

1. On the remaining computers in the network, use the Auction-Tracker CD to install the Database Runtime Engine from the Install On Your Office Network option.

1. On each workstation, using Network Places or Windows Explorer, browse to the Auction Night Server and create a shortcut on the workstation's desktop to auction.exe located on the Auction Night Server in the \Tracker\Auct-Tr\Bin folder.

### Returning Auction-Tracker To The Nonprofit
Upon conclusion of the event, event data must be transferred back to the computer where Auction-Tracker was initially installed and currently maintained. Assuming that just the data in Auction-Tracker was modified (no additions to the User-Docs or Pics folders; no new updates downloaded and installed), the following method of Backup and Restore is the preferable way to return data to the permanent installation.

1. Verify that Auction-Tracker is not running on any of the workstations in the network. Once verified, from the Auction Night Server, start Auction-Tracker. If other users are running the application, the data transfer will not copy correctly. (Files will be missing as a result!).

1. From the Utilities menu, select Backup Data Files and create a backup. By default, the backup files are saved to the Tracker\Auct-Tr\Archive folder.

1. Using Windows Explorer from the Windows operating system, copy the backup file to the USB Flash drive.

1. Next, plug the USB Flash Drive into the permanent installation computer (server if on the network) and use Windows Explorer to copy the backup file to the \Tracker\Auct-Tr\Archive folder.

1. Finally, start Auction-Tracker from the permanent installation computer and select Restore Data Files from the Utilities menu. Select the backup file created and moved to the original installation computer and follow the on-screen steps to restore the organization's data.

### Additional Notes<br>
(Key Logistics For The Bank)

* Please remember to bring the Auction-Tracker CD to the event. Auction-Tracker cannot be installed without it.

* Follow the instructions found in the Guide To Getting Started to install the software and remember, Auction-Tracker itself is only installed on one computer. Not every computer on the network.

* Computers that are used for checkout should be set up at the venue by no later than 11a. local time. This provides the individual in charge of the network plenty of time to test and resolve any issues well before the start of the event and prevents panic. Preparation does not end when the event staff leaves the office. Access to the information is key to completing the event.




KB Document:   #080206-003

Original Post:  08/02/06

Last Updated:   03/22/12

Application(s) Affected:   Auction-Tracker | Generation 3
