## Criteria

* Should not have the proposal label:        `-label:proposal`
* Should not have the breaking-change label: `-label:breaking-change`
* Should have tests:                         `label:tests`
* Should have checks passing:                `status:success`
* Should not be [WIP]:                       `NOT [WIP] in:title`

Filter ([Link](https://github.com/terraform-providers/terraform-provider-aws/pulls?q=is%3Apr+is%3Aopen+-label%3Aproposal+-label%3Abreaking-change+label%3Atests+status%3Asuccess+NOT+%5BWIP%5D+in%3Atitle+sort%3Areactions-%2B1-desc+)): `is:pr is:open -label:proposal -label:breaking-change label:tests status:success NOT [WIP] in:title sort:reactions-+1-desc` 

## Candidates

<!--
Reference	Title	Thumbs
#11162	Add Resource & Data Source aws_ec2_transit_gateway_peering_attachment	114
#10256	Add resource aws_cloudwatch_event_bus	85
#12183	resource/aws_elasticsearch_domain: Add advanced_security_options for enabling fine grained access control	73
#10560	New resource - aws_ec2_client_vpn_route	28
#8876	Supporting EIPs with specified BYOIP addresses	25
#12574	Support weighted target groups in forward lb_listener default action and lb_listener_rule resource	24
#12218	Add enable_acceleration for aws_vpn_connection	22
#11000	Add `private_ips` attribute to `aws_lb` resource	8
-->

| Reference | Title                                                                                                     | Thumbs |
|-----------|-----------------------------------------------------------------------------------------------------------|--------|
| #11162    | Add Resource & Data Source aws_ec2_transit_gateway_peering_attachment                                     | 114    |
| #10256    | Add resource aws_cloudwatch_event_bus                                                                     | 85     |
| #12183    | resource/aws_elasticsearch_domain: Add advanced_security_options for enabling fine grained access control | 73     |
| #10560    | New resource - aws_ec2_client_vpn_route                                                                   | 28     |
| #8876     | Supporting EIPs with specified BYOIP addresses                                                            | 25     |
| #12574    | Support weighted target groups in forward lb_listener default action and lb_listener_rule resource        | 24     |
| #12218    | Add enable_acceleration for aws_vpn_connection                                                            | 22     |
| #11000    | Add `private_ips` attribute to `aws_lb` resource                                                          | 8      |
