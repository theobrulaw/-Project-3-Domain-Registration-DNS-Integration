# Project 3: Domain Registration + DNS Integration

## Objective

This lab demonstrates how to register and configure a custom domain using Amazon Route 53 and integrate it with an Elastic Load Balancer (ELB) to provide reliable, branded DNS-based access to a highly available web application.

The project reflects real-world DNS architecture used in production cloud environments to route user traffic efficiently while maintaining scalability and resilience.

---

## Architecture / Environment Overview

The environment consists of:

- Custom domain registered with Amazon Route 53 (or external registrar)  
- Amazon Route 53 public hosted zone  
- Application Load Balancer (ALB) as traffic entry point  
- EC2 instances deployed across multiple Availability Zones  
- CloudWatch health monitoring  

### Traffic Flow

User → Route 53 → ELB → EC2


### Core Components

- **Route 53 Domain & Hosted Zone:** DNS name resolution and routing  
- **Alias Records:** Map domain directly to ELB without IP addresses  
- **Application Load Balancer:** Distributes inbound traffic  
- **EC2 Backend:** Application servers serving website content  

---

## Prerequisites

- AWS account with Route 53, EC2, and ELB permissions  
- Registered domain name  
- Existing load-balanced EC2 environment  
- Basic understanding of DNS (A records, TTL, name servers)  

---

## Steps Performed

1. Registered a domain through Route 53 (or connected external registrar)  
2. Created a public hosted zone for the domain  
3. Updated name server records with registrar  
4. Created A alias record pointing to the ELB  
5. Verified DNS propagation  
6. Tested domain resolution and site accessibility  
7. Confirmed traffic routing to backend instances  

---

## Validation & Verification

The setup was validated by:

- Domain successfully resolving to ELB DNS endpoint  
- Website loading through custom domain  
- Route 53 health status reporting healthy targets  
- Load balancer distributing requests across EC2 instances  

### Key Observations

- DNS alias records simplify infrastructure updates  
- No static IP management required  
- Global resolution performance remained consistent  

---

## Security & Operational Considerations

- DNS records limited to required endpoints  
- Ready for HTTPS via AWS Certificate Manager  
- Health checks improve availability and failover  

### Operational Trade-offs

- TTL impacts update speed vs caching  
- Managed DNS reduces ops burden but adds dependency  
- Domain renewal and hosting costs  

---

## Lessons Learned

- DNS is foundational to cloud application availability  
- Route 53 alias records integrate cleanly with AWS services  
- Proper domain configuration improves professionalism and reliability  

### Future Improvements

- Enable HTTPS with ACM certificates  
- Implement Route 53 failover routing policies  
- Add latency-based routing  
- Integrate CloudFront CDN  

---

## Project Summary

Configured a custom domain using Amazon Route 53 and integrated DNS routing with an Elastic Load Balancer to provide branded, highly available access to a scalable EC2 backend.

This project demonstrates production-ready DNS design and traffic routing in AWS.
