# Personal-Portfolio-Webs
Personal Portfolio Website
// routes/projectRoutes.js
const express = require('express');
const router = express.Router();
const Project = require('../models/Project');

// Get all projects
router.get('/projects', async (req, res) => {
  try {
    const projects = await Project.find().sort({ createdAt: -1 });
    res.json(projects);
  } catch (err) {
    res.status(500).json({ error: 'Server error fetching projects' });
  }
});

// Post contact message (optional feature)
router.post('/contact', async (req, res) => {
  const { name, email, message } = req.body;
  // Handle storing message or emailing it via Nodemailer
  res.status(200).json({ success: true, message: 'Message sent!' });
});

module.exports = router;
