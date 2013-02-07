RFC Schema
==========

# Abstract

This document is to outline the schema for how the browser capabilities project should have it's xml schema define. It will outline how to define each capability for any browser.

# Introduction

There needs to be a standard way to define a browser and what that browser is able to do. With the Browscap project coming to an end, it is at a point where the community will be able to pick this up and keep the database up to date. The database is defined as an xml file, however it should be able to be converted into any other format such as: json, yaml.

This RFC will describe the format of the xml document.

# XML Format

    <browsercaps>
        <browser>
            <capability_name>value</capability_name>
        </browser>
    </browsercaps>