# Email Authentication and BEC in Microsoft 365

Senior capstone, B.S. in Cybersecurity, Utica University (May 2026)

## Research Question
How do misconfigured or unenforced email authentication mechanisms contribute to Business Email Compromise (BEC) attacks in Microsoft 365 environments for small to mid-sized businesses?

## Approach
Analysis of academic research and Microsoft documentation, comparing recommended configurations with how SPF, DKIM and DMARC are set up in practice.

## Key Findings
- Having SPF, DKIM and DMARC available doesn't mean a business is protected
- Leaving DMARC in monitoring mode was the most damaging misconfiguration
- Limited staff and knowledge make these gaps more likely in smaller businesses

## Recommendations
- Review DMARC reports monthly
- Update SPF records whenever a new sending service is added
- Set up DKIM for every service that sends email
- Move DMARC to enforcement gradually

[Read the paper](Nadarevic_Capstone.pdf)
