Welcome to the InfoSyncServices wiki! Here, we invite everyone to contribute and participate in the effort to grow an open, trusting and trustworthy digital extension of human identity. This is the wiki of the parent repository for multiple digital identity management projects.

# Purpose

Digital identity management will be an ever more important component of human interaction with internet services. For example, it can be expected that your devices will slowly replace the current forms of identification accepted by governments and financial service providers such as banks and insurance companies. As this happens, it will be important to consider both the systems required and provided by groups such as the one fostered here, and also the real world systems and implications of these changes. While it is outside the scope of this project to effect policy change such that all members of society are provided the devices required to effectively use the service developed here, please reflect personally on this need. Other policies may be required to facilitate the transition from control of identity from large organizations to individuals. For example, many social data providers operate using privacy policies that prevent individuals from controlling how some of their information is used and shared.

# Vision

In order to support the growing importance of our individual and group digital identities, a number of systems and services must be grown and nurtured. Aggregators will be used as both intermediary providers and as validators of individuals' information, and auditing organizations will help validate the reliability and security of the aggregator services. The foundations of such schemes are already laid out by organizations such as the [Open Identity Exchange (OIX)](http://openidentityexchange.org/). As this happens, the foundations for a reliable system that can manage and share identity information will be of paramount importance. While the security and encryption schemes required to prevent identity theft will always, ultimately rely on individual vigilance in the non-digital realm, forcing cross checks across multiple parties and devices can help protect each person's identity and minimize the individual's efforts required to effectively protect oneself.

It will be important that the individual remain the primary party responsible for validating any and all information pertaining to herself or himself, and at the same time, organizational entities with greater resources and scale should remain the primary parties liable for identity theft in cases that it still occurs. Large organizations should be expected to extend trust by default to a much greater extent than individuals because they have the security of doing to and can more easily and effectively bear the impacts of fraud. For example, in elections, while fraud negatively impacts all of those participating, the organization of the country itself will largely remain intact as it is backed by the culture and history that define it, and yet, an individual who's identity was stolen and violated in order to commit the fraud might easily be tarnished. Therefore, it is important to institutionalize as many protections as possible, both in terms of privacy and control of identity management at the individual level and in terms of responsibility, reliability and security at the organizational level. By distributing and auditing all of the intermediary services required to provide identity services, it will be possible to create robust, reliable and secure networks that facility not only identity management but also trust and trustworthiness among large portions of networks' participants, both individuals and organizations.

# Goal

This repository and the project surrounding it aims to provide free and open software and software development services that fit the various component parts of the network infrastructure required to achieve the above vision. It also aims to provide a sample implementation designed for others to spawn real implementations and a real implementation of each service developed here. As the services grow and thrive, it will be necessary to also develop a sustainable revenue model.

# Breakdown of Services

Many players and services are required to create a healthy ecosystem around digital identity management. While acknowledging the domain expertise required to implement and maintain various technologies, we must strive to keep these services as simple and transparent as possible.

## Personal Data Store (PDS)

Central to individual identity management control is the ability for people to personally determine where and what data they will save. This data should always exist in encrypted fashion.

## Identity Sharing Controls

Central to privacy is an individual's ability to determine who should have access to their data, and for how long that data can be persisted and further shared among additional parties. For the purposes of ensuring historical accuracy of negative data, certain information should be allowed to persist outside of the individual's control for a given period of time before its deletion becomes mandatory. This data must also reflect a disputed status whenever it is or has been in dispute.

## Identity Aggregators and Distributors

Because personal devices cannot effectively handle request traffic reliably or in volume, and because organizations can provide such services at scale, thus realizing energy and monetary efficiencies, it makes sense that individuals will want to use aggregators and distributors that they choose to trust in order to communicate their information out to those entities for whom have authorized such sharing. It is important that multiple such organizations exist and ideally, most individuals would trust more than one of them.

## Auditors for Identity Aggregators and Distributors

As an additional security measure, at least for a while while the services here are maturing to form a robust and reliable ecosystem, independent auditing organizations should be encouraged to exist as a check and balance system on the organizations that underpin the other services listed here. Effective encouragement of auditors may require policy incentives.

## Identity Dispute Mediators (Primarily a Non-Digital Service)

Inevitably, there will exist discrepancies between the identity that individuals maintain and their identities as maintained by other parties. These discrepancies must not occur between individuals and aggregators/distributors. The aggregator/distributor is beholden to individual for maintaining the individuals identity as the individual reports it. However, aggregators/distributors may also maintain the records of discrepancies as reported by external entities.

In cases where discrepancies arise, if the organization maintaining the discrepant data does not file a dispute within a given period of time, the individuals reported data must replace the discrepant data. Organizations maintaining discrepant data must be notified of the discrepancy and their need to act on it. The mediator should provide minimal digital services to perform the notifications, and they should maintain minimally digital and non-digital services to reach out in cases of discrepancy in order to attempt to resolve the dispute.