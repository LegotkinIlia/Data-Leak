# Data-Leak

### Project Description

This project was completed as part of the Google Cybersecurity Certificate program and focuses on documenting and analyzing a data exposure incident caused by improper access controls and human error.

### Skills Learned

-Incident documentation and reporting

-Identifying data exposure and information disclosure risks

-Analyzing access control failures

-Understanding the impact of human error in security incidents

-Applying incident response concepts and structured analysis

-Evaluating risks related to third-party sharing

-Recognizing the importance of least privilege and access revocation

-Communicating security incidents clearly and professionally

### Steps:

**Incident summary:** A sales manager shared access to a folder of internal-only documents with their team during a meeting. The folder contained files associated with a new product that has not been publicly announced. It also included customer analytics and promotional materials. After the meeting, the manager did not revoke access to the internal folder, but warned the team to wait for approval before sharing the promotional materials with others.

During a video call with a business partner, a member of the sales team forgot the warning from their manager. The sales representative intended to share a link to the promotional materials so that the business partner could circulate the materials to their customers. However, the sales representative accidentally shared a link to the internal folder instead. Later, the business partner posted the link on their company's social media page assuming that it was the promotional materials.

| Control | Least Privilege |
|--------|-------------|
|Issue(s) |Access to the internal folder was not limited to the sales team and the manager. The business partner should not have been given permission to share the promotional information to social media.|
| Review | NIST SP 800-53: AC-6 addresses how an organization can protect their data privacy by implementing least privilege. It also suggests control enhancements to improve the effectiveness of least privilege |
| Recommendation(s)|Restrict access to sensitive resources based on user role. Regularly audit user privileges |
| Justification | Data leaks can be prevented if shared links to internal files are restricted to employees only. Also, requiring managers and security teams to regularly audit access to team files would help limit the exposure of sensitive information. |


