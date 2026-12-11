Amazon EBS (Elastic Block Store) is a block-level storage service provided by AWS. It is mainly used to store data for EC2 instances (virtual servers).

Think of an EBS volume as a hard disk attached to an EC2 instance.

For example:

EC2 instance = Computer/server.

EBS volume = Hard disk.

Operating system = Windows or Linux installed on the server.

EBS volume stores OS files, applications, databases, logs, and other data.

Types of EBS Volume

1. General Purpose SSD (gp3 / gp2)

Recommended for most workloads
Balanced price and performance.

Used for EC2 root volumes, websites, applications, and normal databases.

gp3 is generally the preferred starting choice.

Dell RJKM5 3.84TB PCIe Gen4 NVMe Read Intensive U.3 SSD
 
2. Provisioned IOPS SSD (io1 / io2)

High-performance storage.

Used for large databases and business-critical applications.

Suitable when consistent, high IOPS performance is required.

Seagate 8 TB hard drives
 
3. Throughput Optimized HDD (st1)

Designed for high-throughput workloads.

Used for big data, log processing, and data warehouses.

Not suitable for boot volumes.

Seagate 8TB Archive HDD listed at amazing prices
 
4. Cold HDD (sc1)

Low-cost HDD storage.

Used for infrequently accessed data.

Not suitable for boot volumes.

How to Create an EBS Volume in AWS 

step 1: Open AWS Console
Log in to your AWS account.

Search for EC2.

Open the EC2 dashboard

find Elastic Block Store.

Click Volumes.

Step 2: Create the volume
Click Create volume.

Select the volume type: gp3.

Enter the volume size: 10 GiB.

Select the Availability Zone.

Step 3: Configure additional settings
Setting

Example

Volume type

gp3

Size

10 GiB

IOPS

Default

Throughput

Default

Availability Zone

Same as EC2

Encryption

Enable

Tags

Name = My-EBS-Volume

Click Create volume.

Step 4: Attach the EBS volume
Select your newly created volume.

Click Actions.

Select Attach volume.

Select your EC2 instance.

Enter the device name, for example /dev/sdf.

Click Attach volume.

How to delete volume

1) detach volume 
2) delete volume
