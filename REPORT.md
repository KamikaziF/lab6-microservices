# Lab 6 Replicas & Ops -- Project Report

## What I predicted

Eureka won't immediately remove the 3333 instance when it gets killed, but it will eventually remove it at about 1 minute.
Renews are sent twice every minute, so we expect 2 out of the 8 renews to fail for at least a minute before Eureka notices it.
For requests, as the load balancer uses round-robin, we expect half of the requests to fail for as long as Eureka doesn't notice the failure,
which is expected to be at around 1 minute.

## What I observed

Firstly I've booted up the system and checked the current instances alive in the replicas with Eureka
![Registration](docs/screenshots/registration.png)

![Dashboard](docs/screenshots/dashboard.png)

Then I've changed the `accounts-service.yml` port to 2222 and with curl I've checked what the config server serves

![Config Server](docs/screenshots/configuration.png)

Then we now start a new instance

![New instance](docs/screenshots/labList.png)

![Two accounts instances](docs/screenshots/two-instances.png)

We see two instances correctly booted up, with different ports

Then now we crash the 3333 instance and check the probes. Before we have threshold 8, renews 8, lease expiration false.

![Dead instance](docs/screenshots/labListDead.png)

![Probe crash](docs/screenshots/probe.png)

We see that half of the request give 500 starting at about 11:25:58, it means that half of the request goes to the dead instance, as expected. We have threshold 8, renews 6, lease expiration false.

![After the crash](docs/screenshots/crash.png)

We see the dashboard with the emergency line, this is due to renews being <= threshold. During the time I've spent before reviving the 3333 instance, it was always in Eureka

Now we try to recover the dead instance. The option I chose is to restart the 3333 instance. When I reboot it, at about 11:48:48 we see the last 500, then it starts to answer the heartbeats and connections correctly on the same port

![After your operation](docs/screenshots/recovery.png)

## What I changed

I've simply modified the `accounts-service.yml` file to use the 2222 port as task 3 asks.

I've decided to simply reboot the dead instance to fix it, because it doesn't require to modify the Eureka configuration and otherwise it would have caused other types of problems.

## Technical decisions

The threshold when we have 2 instances is the following:
threshold = int((4 + 1) × 2 × 0.85) = int(8.5) = 8

Before the crash:
4 clients * 2 = 8 heartbeats/min !> 8

After the crash:
3 clients * 2 = 6 heartbeats/min !> 8

The threshold doesn't lower after killing one instance. Eureka still expects 4 clients

Eureka maintains the instances to maintain self-preservation, since it is assuming that there's a network partition going on. This avoids a network partition where it affects many healthy instances at once causing Eureka expiring all and empties the registry. In this laboratory, as there are very few instances that the +1 leaves the threshold the same as the heartbeats

My solution would be easy to apply, since it's simply restarting a service/instance, but depending on how complex to restart or how long it takes to boot up, it may take a while before the system becomes healthy again. There is also the possibility that the instance suddenly wakes up while we are trying to boot up a new instance, causing then a conflict.

Using `labStop` means that the instance shuts down cleanly and it gets removed from Eureka. For Eureka it doesn't mean it has crashed or suddenly stopped responding, it may simply mean that an instance is getting shut down for maintenance for example.

What I've got wrong is that Eureka would remove the instance, but in reality it keeps it listed for the reason I've mentioned before. I expected it to remove it since it's a service that doesn't respond and this makes that half of the requests would fail but i forgot to take into account that the expiration was always disable before the crash. The error didn't just last one minute, it lasted as long as the instance is down.

## How I verified

I  ran all the commands listed on the guide in order (labUp, labStart, labKill, labProbe, labList every minute, curl Config Server, Select-String on logs y check), checking timestamps and dashboard reloads . I've used less time to check that everything is going to plan, as it is very easily verifiable when it's starting to behave on one way or another.

## AI disclosure

- **Tools / skills:** Claude Code
- **Purpose:** To help me guide through the steps, to help me verify my results and to explain some things that weren't clear to me.
- **Representative prompts:** "Can you help me and guide me through this step?"
- **Affected files/sections:** `config/config/accounts-service.yml`
- **Validation steps:** I've made sure the commands that it ran were correct
- **Human-reviewed:** All the predictions, results, crash and recovery methods are all done by me. All screenshots are also done by me. I've made sure the output of the commands that it ran were correct.

