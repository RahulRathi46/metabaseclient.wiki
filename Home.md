Welcome to the Metabase Client wiki!


Metabase Client
========================

A python wrapper for Metabase API

--------------

Index

- Installation
- Usage

---------------

Installation

``pip install MetabaseClient``


------------------

Usage

- import py package

    import MetabaseClient as MC

- init client

    client = MC.Client()
    client.authenticate(url,username,password)

    or

    client = MC.Client(url,username,password)

    or

    client = MC.Client(url,token)


- Stored Queries or Cards

    client.card().get()

- Stored dashboard

    client.dashboard().get()

- Get Utils

    client.utils()

    client.utils().bug_report_details()
    client.utils().logs()
    client.utils().random_token()
    client.utils().stats()
    client.utils().password_check(password)






