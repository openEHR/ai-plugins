# The Minor change notice

A Minor change is decided by two SEC approvals on the pull request, followed by a notice
period on Discourse in which anybody can object (`change-workflow.md`, "Minor change"). The
notice is one reply in the Discourse topic
[MINOR Change reviews](https://discourse.openehr.org/t/minor-change-reviews/17544), one reply
per change, written from the template below and pinging every SEC member.

Draft the reply for the user to post. Post it yourself only when the user asks and a tool that
can post to Discourse is connected.

## When to write it

As soon as the collection pull request of a Minor change has its second approval. Check first,
and say what does not hold instead of writing the notice:

- Every pull request of the change carries the `minor` label. A missing label is added before
  the notice, not after.
- Two SEC members other than the author approved the collection pull request, and no review
  asks for changes.
- The pull requests can be merged. With a merge conflict, say so; "ready to merge" is then not
  true yet.
- The ticket is open, names the pull request, and has its Component/s set. A ticket already
  closed is reopened or explained before the notice goes out.
- The change has no notice in the topic yet. Read the topic before drafting.

## Template

```
**Minor change, notice period: <KEY>**

<What changes, in one or two sentences, with the class, attribute or file named.>

- Ticket: <Jira URL>
- Collection PR: <full URL>
- Related PR: <full URL, one line per other pull request>

The change has its <two | three> SEC approvals and is ready to merge. As a Minor change it now has a two-week notice period, until <YYYY-MM-DD>: anybody can review or comment on the pull request. An objection moves it up to a Major change; without one it is merged after that date.

<ping line>
```

- A change with one pull request has the line `Pull request: <full URL>` instead of the
  collection and related lines.
- **Notice period.** Two weeks from the day the reply is posted, as in the notices posted so
  far. The approved workflow asks for one week; never give less than that. Write the end date
  out.
- Summary and links only. The reasoning is in the ticket and the pull request.

## Comment on the pull request

The notice period is also recorded where the change is: a comment on the collection pull
request, posted on the same day as the Discourse reply, with the same end date.

```
Minor change with two SEC approvals. Notice period of two weeks, from <YYYY-MM-DD> to <YYYY-MM-DD>: <URL of the Discourse reply>. Review and comments are welcome until then; an objection moves it up to a Major change. Merge after that date.
```

- One comment, on the collection pull request only. The other pull requests of the change
  already point to it.
- Link the reply itself, not only the topic. When the reply is not posted yet, draft the
  comment with the topic URL and say that the link has to be replaced.
- Like the notice, it is drafted for the user; post it only when the user asks
  (`tracker-writing` skill for the form).
- Whoever merges checks this comment for the date. A pull request with two approvals and no
  such comment has not started its notice period.

## Who is pinged

Every SEC member except the person who posts the notice. Members as listed on the openEHR
website on 2026-12-04, with their Discourse usernames:

| Member | Discourse |
|---|---|
| Rong Chen (co-chair) | `@rong.chen` |
| Sebastian Iancu (co-chair) | `@sebastian.iancu` |
| Boštjan Lah (co-chair) | `@Bostjan_Lah` |
| Seref Arikan | `@Seref` |
| Thomas Beale | `@thomas.beale` |
| Diego Boscá Tomás | `@yampeku` |
| Sebastian Garde | `@sebastian.garde` |
| Birger Haarbrandt | `@birger.haarbrandt` |
| Joost Holslag | `@joostholslag` |
| Shinji Kobayashi | `@shnj.kobayashi` |
| Severin Kohler | `@SevKohler` |
| Mattijs Kuhlmann | `@MattijsK` |
| Ian McNicoll | `@ian.mcnicoll` |
| Bjørn Næss | `@bna` |
| Matija Polajnar | `@matijap` |
| Pablo Pazos Gutiérrez | `@pablo` |
| Erik Sundvall | `@erik.sundvall` |
| Xabier Michelena Vegas | `@xabiermichelena` |

The ping line, to copy; remove the person who posts:

```
@rong.chen @sebastian.iancu @Bostjan_Lah @Seref @thomas.beale @yampeku @sebastian.garde @birger.haarbrandt @joostholslag @shnj.kobayashi @SevKohler @MattijsK @ian.mcnicoll @bna @matijap @pablo @erik.sundvall @xabiermichelena
```

- This list is the SEC membership, not the GitHub team `openEHR/sec`, which also holds people
  who are no longer members. When the membership changes, update the table and the line.
- Discourse limits the number of people one post may mention. If the post is refused, put the
  second half of the ping line in a reply directly below.

## After the notice

- An objection in the topic or on the pull request moves the change up to a Major change: tell
  the user, do not merge.
- Without one, the pull requests are merged after the end date given in the pull request comment, the collection last, and the
  ticket is closed with its Fix Version (SKILL.md, "Release allocation").
