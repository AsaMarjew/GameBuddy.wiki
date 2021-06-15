_Auteur: Asa Marjew_

# Algemeen
Nodemailer is een module van Node.js wat het verzenden van e-mails vanuit de server mogelijk maakt. Op deze manier kunnen gebruikers of andere betrokkenen een bericht krijgen wanneer er bijvoorbeeld iets gewijzigd is in hun account.

# Gebruik
In dit project zal het toegepast worden wanneer er een verandering heeft plaats gevonden binnen een account, denk aan wijzigingen of verwijdering. De gebruiker krijgt op dat moment een e-mail binnen met het desbetreffende onderwerp.  (Rachel, 2021; Reinman, z.d.; W3Schools, z.d.).

# Voorbeeld code
```
var nodemailer = require('nodemailer');

var transporter = nodemailer.createTransport({
  service: 'gmail',
  auth: {
    user: 'youremail@gmail.com',
    pass: 'yourpassword'
  }
});

var mailOptions = {
  from: 'youremail@gmail.com',
  to: 'myfriend@yahoo.com',
  subject: 'Sending Email using Node.js',
  text: 'That was easy!'
};

transporter.sendMail(mailOptions, function(error, info){
  if (error) {
    console.log(error);
  } else {
    console.log('Email sent: ' + info.response);
  }
});
```

# Alternatieve


# Bronvermelding
* Rachel, T. B. (2021, 29 april). How to Use Nodemailer to Send Emails from Your Node.js Server. FreeCodeCamp.Org. https://www.freecodecamp.org/news/use-nodemailer-to-send-emails-from-your-node-js-server/
* Reinman, A. (z.d.). Usage :: Nodemailer. NodeMailer. Geraadpleegd op 11 juni 2021, van https://nodemailer.com/usage/
* W3Schools. (z.d.). Node.js Email. Geraadpleegd op 11 juni 2021, van https://www.w3schools.com/nodejs/nodejs_email.asp
