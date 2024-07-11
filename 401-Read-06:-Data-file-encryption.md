## 1. You have been made responsible for the company’s file server. How would you preserve the three elements of the CIA triad?

To ensure confidentiality, I would employ end-to-end encryption (E2EE) as a robust safeguard. For integrity, I would leverage the hash function already inherent in E2EE, providing verification of data authenticity. Lastly, to guarantee availability, I would establish a high-availability cluster by implementing one or more fail-over servers. This setup ensures seamless continuity, as these servers can instantly take over in the event of the main server experiencing downtime.

## 2. Explain how hashing verifies data integrity using non-technical terms.

Hashing plays a crucial role in ensuring data integrity by generating a unique "tag" for each piece of information. When the end user receives the data, they can compare the original tag with the tag of the received information. If both tags match, it confirms that the data has not been altered or tampered with during transmission or storage, thus guaranteeing its integrity.

## 3. How is hashing and encryption different?

Hashing and encryption serve distinct purposes in the realm of data security. Hashing is a one-way function, meaning that once data is transformed into a hash value, it cannot be reversed or "dehashed" to retrieve the original data. On the other hand, encryption is a two-way function, allowing encrypted data to be decrypted back into its original form with the proper key.