
### Risk Assessment Table

| Use Case                    | Potential Risks                                                | Severity | Likelihood | Mitigation Strategies                                             | Plan to Reduce Impact                                         | Priority  |
|-----------------------------|---------------------------------------------------------------|----------|------------|-------------------------------------------------------------------|---------------------------------------------------------------|-----------|
| **Add Admin**               | Unauthorized access, Data entry errors                        | High     | Medium     | Implement strong authentication, validation, and error messages  | Regularly update authentication protocols, train users        | 1         |
| **Add Worker**              | Unauthorized access, Data entry errors                        | High     | Medium     | Implement strong authentication, validation, and error messages  | Regular audits and validation checks                          | 1         |
| **Sign In**                 | Unauthorized access, Account lockout                          | High     | Medium     | Use secure authentication methods, provide clear lockout recovery| Implement multi-factor authentication, offer self-service unlock options | 2 |
| **Add Participant**         | Unauthorized access, Data entry errors                        | High     | Medium     | Implement strong authentication, validation, and error messages  | Regularly update authentication protocols, user training      | 2         |
| **Add/Delete Project**      | Unauthorized access, Data loss, Dependency issues             | High     | Medium     | Implement strong authentication, validation, and dependency checks| Backup data regularly, ensure dependency checks before deletion| 1         |
| **Find Specific Project**   | Data exposure to unauthorized users, Inaccurate search results| Medium   | Low        | Use access controls, validate search inputs                      | Use encryption, ensure proper access control                   | 3         |
| **Print Report**            | Data exposure, Printer availability issues                    | Medium   | Low        | Use access controls, check printer status before print           | Ensure printer security, regular maintenance checks           | 3         |
| **Find Specific Participant**| Data exposure, Inaccurate search results                     | Medium   | Low        | Use access controls, validate search inputs                      | Use encryption, ensure proper access control                   | 3         |
| **Update Project**          | Unauthorized changes, Data entry errors                       | High     | Medium     | Implement strong authentication, validation, and error messages  | Regular audits, user training                                 | 2         |
| **Fill Details of Participant**| Data entry errors, Validation issues                       | Medium   | Medium     | Validate input fields, provide clear error messages              | Implement auto-validation tools, user training                | 3         |



