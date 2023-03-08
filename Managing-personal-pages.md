This document provides instructions on how to handle personal pages on the [S&T website](https://st.fbk.eu).

We provide each unit's member or collaborator with the possibility to have a personal page on the S&T website. This page can be referenced in publications, presentations, email signatures, and any other relevant place.

# Structure of the pages
Each unit's member or collaborator can have his/her personal page under the [_people/](../../blob/master/_people/) folder; the name of the page must have the following format (lowercase):
<blockquote>
name-surname.md
</blockquote>

Particular nomenclative rules:
- in case of multiple names or surnames, they must all be separated by dashes (e.g., Marco Antonio De Angelis -> marco-antonio-de-angelis);
- in case of punctuation characters, they must be removed (e.g., Giuseppe Dall'Orso -> giuseppe-dallorso);
- in case of accented characters, they must be normalized (e.g., Eleonora Chistè -> eleonora-chiste).

The personal pages are structured as follows:
- Header (name, surname, role within the unit)
- Picture
- Biography*
- Personal contacts
- Personal links*
- List of publications (automatically extracted, only FBK-related)

The sections with an asterisk (*) can be updated directly by the page's owner. The next sections aim to illustrate how to customize those sections.

Upon creation, the personal page will be displayed as a link in your personal card on the [website](https://st.fbk.eu/people/). The link of the page follows the format (**without** the <tt>.md</tt> extension):
<blockquote>
https://st.fbk.eu/people/name-surname
</blockquote>

# How to edit
## Technical indications
To update the website, you need to modify the repository [stfbk.github.io](https://github.com/stfbk/stfbk.github.io) by following the indications below.

1. Open the file that you need to edit and click on the "pencil" icon.

![](https://drive.google.com/uc?export=view&id=1053DjvwkD0W4kGTpOuQAaVvDo48RP33R)

2. Edit the content of the page (see [below](#edit-your-page)) and click on the "Propose new file" button.

![](https://drive.google.com/uc?export=view&id=102qzYl7fhh1v-WYs45bni0Uxpyb1YS-5)

3. Click on the "Create pull request" button.

![](https://drive.google.com/uc?export=view&id=102fmoTE-974KCbPu-tdqHNLWRl1_h7QQ)

4. Click again on the "Create pull request" button. As a result, your local fork is proposed to be merged to the master branch of the website (upon approval of an administrator).

![](https://drive.google.com/uc?export=view&id=1-ztSP-SBTS4h5l4RGztBsF_yOzUO9QS_)

5. After your pull request is accepted, you can delete your local fork.

## Edit your page
Your personal page must start with the following preamble, so please do not modify it:

```yaml
---
person: *your unique ID*
---
```

### Edit your biography
After the preamble (i.e., after the closing `---`), you can insert your biography by using [Markdown](https://www.markdownguide.org/) syntax.

Biographies should be strictly related to personal/working experiences.

### Edit your personal links
Within the preamble (i.e., before the closing `---`), you can place the following structure:
```yaml
links:          # List of external links (more name-value pairs can be added)
  - name:         # Name of the external service (see below)
    value:        # Value for the specific external service (see below)
```

Here you can find a list of links that you can insert within your profile. Use the related name under the <tt>name</tt> field, and the <tt>\*value\*</tt> extracted from the URL under the <tt>value</tt> field:
<table>
  <thead>
    <tr>
      <th>Name</th>
      <th>Description</th>
      <th>Value to insert</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>ACM</td>
      <td>User's profile on ACM Digital Library</td>
      <td><tt>https://dl.acm.org/profile/<b>*value*</b></tt></td>
    </tr>
    <tr>
      <td>CV</td>
      <td>User's curriculum vitae</td>
      <td><tt><b>*value*</b></tt> (whole URL)</td>
    </tr>
    <tr>
      <td>dblp</td>
      <td>User's profile on DBLP</td>
      <td><tt>https://dblp.uni-trier.de/pid/<b>*value*</b>.html</tt></td>
    </tr>
    <tr>
      <td>IEEE</td>
      <td>User's profile on IEEE Xplore</td>
      <td><tt>https://ieeexplore.ieee.org/author/<b>*value*</b></tt></td>
    </tr>
    <tr>
      <td>GitHub</td>
      <td>User's profile on GitHub</td>
      <td><tt>https://github.com/<b>*value*</b></tt></td>
    </tr>
    <tr>
      <td>GoogleScholar</td>
      <td>User's profile on Google Scholar</td>
      <td><tt>https://scholar.google.com/citations?user=<b>*value*</b></tt></td>
    </tr>
    <tr>
      <td>LinkedIn</td>
      <td>User's profile on LinkedIn</td>
      <td><tt>https://www.linkedin.com/in/<b>*value*</b></tt></td>
    </tr>
    <tr>
      <td>ORCID</td>
      <td>User's profile on ORCID</td>
      <td><tt>https://orcid.org/<b>*value*</b></tt></td>
    </tr>
    <tr>
      <td>ResearchGate</td>
      <td>User's profile on ResearchGate</td>
      <td><tt>https://www.researchgate.net/profile/<b>*value*</b></tt></td>
    </tr>
    <tr>
      <td>Twitter</td>
      <td>User's profile on Twitter</td>
      <td><tt>https://twitter.com/<b>*value*</b></tt></td>
    </tr>
    <tr>
      <td>Website</td>
      <td>User's personal website</td>
      <td><tt><b>*value*</b></tt> (whole URL)</td>
    </tr>
  </tbody>
</table>

# Enquiry
For any enquiry (including proposals for new services to allow as external links), please contact Marco.