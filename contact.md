---
layout: layout
title: Contact Accord Watertech & Infrastructure
description: Reach Accord Watertech for tender queries, technical documentation, project references, or career applications.
permalink: /contact/
---

<section class="page-intro wrap">
  <h1>Get in Touch</h1>
  <p>For tender documentation, technical datasheets, project references, vendor enquiries, or career applications — reach out directly.</p>
</section>

<section class="contact-blocks wrap">
  <div class="contact-block">
    <h2>General / Business Enquiries</h2>
    <!-- VERIFY: insert general enquiries email -->
    <p><strong>Contact:</strong> General Enquiries</p>
    <p><a href="mailto:">Email us</a></p>
  </div>

  <div class="contact-block">
    <h2>Tender &amp; Pre-Qualification Documents</h2>
    <!-- VERIFY: insert email or route to BD/Tendering Lead -->
    <p><strong>Contact:</strong> Business Development &amp; Tendering Lead</p>
    <p><a href="mailto:">Email us</a></p>
  </div>

  <div class="contact-block">
    <h2>Careers</h2>
    <!-- VERIFY: insert recruitment email -->
    <p><strong>Contact:</strong> Recruitment</p>
    <p><a href="mailto:">Email us</a></p>
  </div>

  <div class="contact-block">
    <h2>Registered Office</h2>
    <p>Navi Mumbai, Maharashtra, India</p>
    <!-- VERIFY: confirm full registered address before publishing -->
  </div>
</section>

<section class="contact-form wrap">
  <h2>Send an Enquiry</h2>
  <!-- VERIFY: this form has no backend configured; wire up a submission handler before launch -->
  <form class="enquiry-form">
    <label for="name">Name</label>
    <input type="text" id="name" name="name" required>

    <label for="organisation">Organisation</label>
    <input type="text" id="organisation" name="organisation">

    <label for="designation">Designation</label>
    <input type="text" id="designation" name="designation">

    <label for="enquiry-type">Enquiry Type</label>
    <select id="enquiry-type" name="enquiry-type">
      <option value="tender">Tender / Pre-Qualification</option>
      <option value="technical">Technical Documents</option>
      <option value="vendor">Vendor / Procurement</option>
      <option value="careers">Careers</option>
      <option value="other">Other</option>
    </select>

    <label for="message">Message</label>
    <textarea id="message" name="message" rows="5" required></textarea>

    <button type="submit" class="btn btn--primary">Submit</button>
  </form>
</section>
