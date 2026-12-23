# AWS First EC2 Instance Lab

A guided AWS Academy lab from my NETC 3301 coursework. I practiced launching an Amazon EC2 virtual server and testing a simple webpage through its public address.

## What I practiced

- Used the EC2 launch workflow to initiate a virtual server.
- Reviewed the launch log for successful request initialization, security group creation, and launch initiation.
- Opened the instance's public address in a browser and saw the "Hello World!" page.

## Lab evidence

### Launch log

![Redacted EC2 launch log showing successful initiation](launch-log.png)

### Website response

![Cropped browser page displaying Hello World](website-response.png)

The screenshots are cropped and the instance identifier and public IP address have been removed. The launch log shows initiation, and the browser screenshot shows the page displayed at the time of testing.

## Troubleshooting approach

If the page fails to load, I would check the instance state and status checks, confirm the public address and subnet route, review the security group's HTTP rule, and check whether the web server is running. I would retest after any authorized change.

## What I learned

This lab helped me connect virtual server provisioning with network access and basic web server verification. I also practiced reviewing launch feedback before testing connectivity.

## Reference

[Amazon EC2 documentation](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html)

This was a guided educational lab. No live resources or credentials are included.
