Because not all web sites are structured the same, sometimes the default logic NoSquint uses to determine the site name doesn't work the way you want it to. Using exceptions, you can control how NoSquint determines what constitutes a separate site.

# Use Cases
Exceptions are powerful and expressive, and unfortunately can be confusing. They are specified using a simple custom grammar, not regular expressions. Before going into a detailed explanation, let's first examine some common use-cases. Hopefully one of these examples applies to your case.

1.  **Problem:** different subdomains on SourceForge, e.g. `freevo.sourceforge.net` and `audacity.sourceforge.net`, are wrongly treated as the same site (`sourceforge.net`)  
**Solution:** add an exception with the pattern `*.sourceforge.net`

2. **Problem:** _example.com/users/mary_ and _example.com/users/john_ are wrongly treated as the same site (`example.com`)  
**Solution:** add an exception with the pattern `example.com/users/*`

3. **Problem:** I use Google Mail (`mail.google.com`) and Google Reader (`google.com/reader`) and would like these treated as sites separate from `google.com`  
**Solution:** add an exception with the pattern `mail.google.com`; add another exception with the pattern `google.com/reader`

4. **Problem:** my company's intranet is at `intra.example.com`, but I'd like our wiki, located under `intra.example.com/wiki` to be treated separately from the rest of the intranet.  
**Solution:** add an exception with the pattern `intra.example.com/wiki`

5. **Problem:** Google Mail, Google Groups, and in fact all hosts on Google should be treated as separate sites. But the country (the top-level domain) shouldn't matter. So `mail.google.ca` should be the same site as `mail.google.de`, but a different site from `groups.google.de`, which itself would be the same site as `groups.google.fi`  
**Solution:** add an exception with the pattern `*.google.[*]`

6. **Problem:** my company has several web applications that are distributed across multiple servers. `example.com/server1/apps/app1` should be considered the same site as `example.com/server2/apps/app1`, but there could also be `example.com/server1/apps/app3` that should be a separate site.  
**Solution:** add an exception with the pattern `example.com/[*]/apps/*`

7. **Problem:** same scenario as the previous one, but sometimes the server isn't in the URL, so `example.com/apps/app1` is the same site as `example.com/server1/apps/app1`.  
**Solution:** add an exception with the pattern `example.com/[**]apps/*`

# Gory Details
What follows is a technical explanation of exceptions. If you're not an advanced user, this section may create a fair amount of confusion; refer instead to the use-cases above to follow by example.

Exception patterns may contain zero or more of the following possible wildcards:

    * – When included in the host name, matches any character except a dot ('.'). When included in the path, matches any character except a slash ('/'). Does not match the empty string.
    ** – Matches any sequence of characters. Does match the empty string.

Site names are arbitrary strings that represent a given site and are computed by NoSquint based on the current page's URL and the user-defined list of exceptions. For instance, both `foo.example.com` and `myapp.*.example.com` could be site names, depending on the exceptions defined. NoSquint looks up zoom levels based on the site name. The site name, as determined by NoSquint, can be viewed in the tooltip by hovering over the magnifying glass in the status bar, or by opening the Site Settings dialog by left clicking the magnifying glass in the status bar.

When a wildcard is enclosed in square brackets (i.e. `[*]` or `[**]`), the literal wildcard (`*` or `**`) will be used in the site name instead of the characters the wildcard matches. This is allows you to group together locations. For example, if the page's URL is `google.ca` and you've defined an exception `google.[*]`, the site name will be `google.*`. Since `google.fi` matches this pattern, the site name would also be `google.*`. Therefore, `google.ca` and `google.fi` would be considered the same site.

Hostnames and paths are evaluated separately; an exception pattern is split into two sub-patterns, one for the host, and one for the path. These sub-patterns match substrings, but hosts are right-anchored, while paths are left-anchored. This means that any wildcards specified in the host name will not match any characters in the path, and vice versa. When the hostname part of a pattern is only *, it matches the domain of the page's URL. For example, for `www.google.com`, a single `*` matches `google.com`; for `www.bbc.co.uk` it matches `bbc.co.uk`.

Hostname parts can optionally contain a port number, which is delimited from the hostname with a `:` (colon). For example, `*:8080` will cause port 8080 for all domains to be treated separately, so that `www.example.com` is considered a different site than `www.example.com:8080` (but, assuming no other exceptions than this, `www.example.com:8001` is still considered the same site as `www.example.com` or `www.example.com:4242`).

Any exception whose host part is the null string – in other words, the exception begins with a `/` (front slash) – is applied only to `file://` URLs. So the exception `/home/*` for Linux or `/C:/Users/*` for Windows causes all home directories to be treated distinctly from one another.

When multiple exception patterns match a page's URL, NoSquint will use the exception that matches the most non-wildcard characters in the host name. If there are still multiple exceptions in that narrowed list, the exception that matches the most non-wildcard characters in the path is then chosen. If still there are multiple exceptions, the first one that matched is chosen.