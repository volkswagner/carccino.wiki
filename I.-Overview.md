# Overview

## Introduction

Carccino is a Frappe app that helps users manage their vehicle repair shop. From estimation and inspection to repair and invoicing, Carccino supports it all.

## Features

Carccino features are categorized according to the phase :

1. Estimation  
   A Repair Order doc can be created with the status *Estimate Only*. A doc with this status means that a customer requested for a quick inspection and an expense quotation.  
2. Inspection  
   Once a Repair Order is pushed to the *Initiated* status, inspection Checklist/s can be added. Checklists can be derived from a Checklist Template or created manually.  
3. Repair  
   The Repair Order status can be changed according to its realtime progress. The available statuses for this phase are *Active, Under Inspection, Repairing* and *Awaiting Parts.* A checklist for services rendered (presented through pills) is also available for easy tracking.  
4. Invoicing  
   If the Repair Order is accomplished or set to *Complete*, a ‘Create Sales Invoice’ button is available in the form to trigger the creation of a Sales Invoice doc. And when Payment Entry is made against the Sales Invoice, the Repair Order will be closed.