# CI5105
# Programming II
# Software Application Development Coursework (30%)
# Java CV Management Application

## CV Sections  
You will develop the following CV sections:  

**User**   
**Experience**  

You have initial sample data in **cv_data.csv** which your application should be able to parse into your application's data model.  

## Mock-ups of interface
The suggested look-and-feel of the application is shown below. 

Do note the following:
   * These diagrams were not screen-captures from an actual Java application, these were designed on a mock-up tool and your 'design' will inevitably be different.

### User

__In the User section__, the user may have several ways in which they present their name, title and email. 

```plantuml
@startsalt
scale 1
title CV-Builder
header CI5105 Application Coursework
{
    {* File  }
    ...
    {/ **User**| Experience }
    ...
    {/ **Name**| Title | Email }
    {^"Name"
        (X) Scheherazade Taylor         | [edit] | [delete]
        () SJ Taylor                     | [edit] | [delete]
        () Shaz Taylor              | [edit] | [delete]
        "                           "   |[add]
    }
    ...
    {[Prev Section]| \t\t\t\t\t\t\t\t\t\t\t\t | [Next Section]}
}
@endsalt
```

The past choices are there, they may be deleted or updated, or brand-new entries may be added, and once added, they join the list. There are radio buttons next to each choice. The user may pick only one choice from a list.

Note that the "Prev" and  "Next" buttons switch the user from one section to another. Switching between _Name_, _Title_ and _Email_ is done directly through the sub-section tabs. But for switching between the main sections, the user may use either the section tabs or the "Prev" and "Next" buttons.

Below is the detail for the _Title_ sub-section of _User_.
```plantuml
@startsalt
scale 1
title CV-Builder
header CI5105 Application Coursework
{
    {* File  }
    ...
    {/ **User**|  Experience }
    ...
    {/ Name | **Title**| Email }
    {^"Title"
    [X] Include
    \t
        (X) Ms.         | [edit] | [delete]
        () Miss                     | [edit] | [delete]
        () HRH              | [edit] | [delete]
        "                           "   |[add]
    }
    ...
    {[Prev Section]| \t\t\t\t\t\t\t\t\t\t\t\t | [Next Section]}
}
@endsalt
```

Note that there is an _include_ button. If the user does not tick the _include_ button, the information in the _Title_ sub-section will not be saved to the Custom CV.

Below is the detail of the _Email_ sub-section of _User_.

```plantuml
@startsalt
scale 1
title CV-Builder
header CI5105 Application Coursework
{
    {* File  }
    ...
    {/ **User**| Experience  }
    ...
    {/ Name | Title | **Email**}
    {^"Email"
        (X) strong@bob.com              | [edit] | [delete]
        () gmail_account@gmail.com      | [edit] | [delete]
        () k1234567@kingston.ac.uk      | [edit] | [delete]
        "                           "   |[add]
    }
    ...
    {[Prev Section]| \t\t\t\t\t\t\t\t\t\t\t\t | [Next Section]}
}
@endsalt
```

### Experience

__In the Experience section__ — displayed below, there are _Position_ listings. Each role or position the user had is contained by its respective sub-section (tab).

This section works very much like the Education section: the first Position is always mandatory (it will be used in the Custom CV), but subsequent positions are optional (so they have an Include checkbox).

In the screen below, the user has clicked the Position 1 sub-section and is able to edit/add different versions.

```plantuml
@startsalt
scale 1
title CV-Builder
header CI5105 Application Coursework
{
    {* File  }
    ...
    {/ User | **Experience** }
    ...
    {/ **Position 1** | Position 2 }
    {^"Position"
    \t
        () | {+ 
        Freelance Web Developer and Tutor
        Online, June 2020 - present
        Built custom websites for clients using HTML, CSS and JavaScript.
        Tutored students in web development.
        } | [edit] | [delete]
        (X) | {+ 
        Freelance Web Developer and Tutor
        June 2020 - present
        Collaborated with clients to understand their website needs and goals.
        Provided personalised solutions and recommendations.
        Developed strong communication skills, understanding client preferences.
        Managed multiple projects simultaneously, prioritising tasks and meeting deadlines.
        } | [edit] | [delete]
        .
        . | {+ 
        \t\t\t\t\t\t
        "                              "}  |[add]
        .
    }
    ...
    {[Prev Section]| \t\t\t\t\t\t\t\t\t\t\t\t | [Next Section]}
}
@endsalt
```
The Position 2 tab would be very similar in appearance but would have an _Include_ checkbox,The user can then decide whether to include this, or subsequent positions as part of the Custom CV. 

```plantuml
@startsalt
scale 1
title CV-Builder
header CI5105 Application Coursework
{
    {* File  }
    ...
    {/ User | **Experience** }
    ...
    {/ Position 1 | **Position 2** }
    {^"Position"
    [X] Include
    \t
        () | {+ 
        Mentor
        Kingston University London, Sep 2021 - Sep 2022
        Mentoring first-year students and assisting with second-year Labs.
        } | [edit] | [delete]
        (X) | {+ 
        Student Helper
        Kingston University
        Sep 2021 - Sep 2022
        Helping students with their projects
        } | [edit] | [delete]
        .
        . | {+ 
        \t\t\t\t\t\t
        "                              "}  |[add]
        .
    }
    ...
    {[Prev Section]| \t\t\t\t\t\t\t\t\t\t\t\t | [Next Section]}
}
@endsalt
```

The _Position_ component is typically several lines long; but it is stored as a whole; the position title, organisation name, start date, end date, description are stored separately.  If the user wants to change one line and keep the other lines the same, they have to type the other lines again.

### Custom Preview Section  

Every student version must include a simple preview of the Custom CV.  Initially this can read data from **cv_data.csv** ideally via your application's data model. Ultimately the preview should reflect the currently selected radio buttons and any *Include* checkboxes.

NB: You are free to trigger or display the preview through your interface in anyway you think is appropriate. The CV Preview is shown with an 'Okay' button, in your application this might be different and have a specific functionality e.g. <i>save</i>, <i>export</i> <i>print</i> etc.

Below is an example preview for this variant (**Experience**). It assumes:

- **Title** is included and set to `Ms.`
- **Name** selected: `Shaz Taylor`
- **Email** selected: `strongshaz@bob.com`
- **Position 1** entry selected (mandatory)
- **Position 2** included (checkbox ticked) and second statement selected


```plantuml
@startsalt
scale 1
title CV-Builder
header CI5105 Application Coursework
{
    {+
    Custom CV Preview
    ...
    .
    **Personal information**
    \t    Ms. Shaz Taylor
    \t    strongshaz@bob.com
    .
    ...
    **Experience**
    \t    *Positions*
          \t    Mentor
          \t    Kingston University London
          \t    Sep 2021 – Sep 2022
          \t    Mentoring first-year students and assisting with second-year Labs.
    ...
    {\t\t\t\t | [Cancel] | \t\t\t\t\t | [Okay]}
    }
}
@endsalt
```
