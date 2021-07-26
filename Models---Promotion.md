# Promotion Models
I really couldn't think of a better name for these, but this is all related to Campaigns and their comments.
### Campaign
```cs
public ulong UserId {get; set;}

public ulong InitiatorId {get; set;}

public string Id {get; set;}

public string ReasonForCampaign {get; set;}
```
### Campaign Comment
```cs
public long Id {get; set;}

public string CampaignId {get; set;}

public string Content {get; set;}

public ulong AuthorId {get; set;}
```