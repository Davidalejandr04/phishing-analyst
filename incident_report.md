## Incident Summary

A phishinng email impersonating Paypal was detected and analyzed.

## Timeline
- Email received: 14 Jan 2026
- Analysis performed: Same day

## Analysis

The email used a typosquatting domain and failed SPF, DKIM, and DMARC checks.
The sendig IP has a poor reputation and is associated with phishing activity.

## Impact

If successful, this attack could lead to credential theft and account compromise.

## Indicators of Compromise

- Domain: paypa1.com
- IP: 185.234.219.87

## Recommendation

- Block the domain and IP
- Educate users on phishing awareness
- Implement stronger email filtering

