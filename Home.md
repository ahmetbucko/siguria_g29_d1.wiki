Welcome to the siguria_g29_d1 wiki!
using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using System.Windows.Forms;
using System.Security.Cryptography;
using System.IO;

namespace ProjektiFinal_DEScrack_Siguri
{
    public partial class CrackForma : Form
    {
       public FormaKryesore formaKryesore;
       private FormaDekriptimi Decriptionform;


        public CrackForma()
        {
            InitializeComponent();
        }
        
        private void CrackForma_Load(object sender, EventArgs e)
        {
            //formaKryesore = new FormaKryesore();
            //formaKryesore.Show(); 
        }
        private void btnKerko_Click(object sender, EventArgs e)
        {
            try
            {
                txtRezultati.Text = formaKryesore.txtPassword.Text;
                string pass = ((FormaKryesore)formaKryesore).txtPassword.Text;

                //String toSearch = txtRezultati.Text;
                string toSearch = pass;
                String pathSource = @"PasswordDictionary.txt";

                using (StreamReader sr = new StreamReader(pathSource))
                {
                    String line;
                    while ((line = sr.ReadLine()) != null)
                    {
                        if (line == toSearch)
                        {
                           // Console.ForegroundColor = ConsoleColor.Red;
                            txtRezultati.ForeColor = Color.Green;
                            //txtRezultati.Text = "Password is:  " + line.ToString();
                            txtRezultati.Text = line.ToString();
                            Decriptionform = new FormaDekriptimi();
                            //formaKryesore.Hide();
                            //Decriptionform.Show();
                            break;

                        }
                        else
                        {
                            txtRezultati.ForeColor = Color.Red;
                            txtRezultati.Text = "No match found !";
                            Decriptionform = new FormaDekriptimi();
                            Decriptionform.Close();
                        }
                    }
                }
            }
            catch (Exception eX)
            {
                MessageBox.Show(eX.Message);
            }
        }
     

        private void btnFajlli_Click(object sender, EventArgs e) //The button for readin whole file lines
        {
            try
            {
                string value1 = File.ReadAllText("PasswordDictionary.txt");
                txtFajlli.Text = value1;
            }
            catch (Exception eX)
            {
                MessageBox.Show(eX.Message);
            }
        }
        private void btnMbylle_Click(object sender, EventArgs e)
        {
           this.Close();          
        }
        private void button1_Click(object sender, EventArgs e) //Ruaj button
        {
            try
            {
                StreamWriter SavePassword = new StreamWriter("SavePassword.txt");
                MessageBox.Show("Passwordi eshte ruajtur !");
                SavePassword.Write(txtRezultati.Text);
                SavePassword.Close();
            }
            catch (Exception eX)
            {
                MessageBox.Show(eX.Message);
            }
        }

        private void pictureBox1_Click(object sender, EventArgs e)
        {

        }

        private void btnDekripto_Click(object sender, EventArgs e)
        {
            Decriptionform.Show();
        }
    }
}
------------------------------------------------------------------------------
//form_enkriptimi
using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using System.Windows.Forms;
using System.Security.Cryptography;
using System.IO;

namespace ProjektiFinal_DEScrack_Siguri
{
    public partial class FormaKryesore : Form
    {
        public FormaKryesore()
        {
            InitializeComponent();
        }
        public static string Encrypt(string message, string password)
        {
            byte[] messageBytes = ASCIIEncoding.ASCII.GetBytes(message);
            byte[] passwordBytes = ASCIIEncoding.ASCII.GetBytes(password);

            DESCryptoServiceProvider provider = new DESCryptoServiceProvider();
            ICryptoTransform transform = provider.CreateEncryptor(passwordBytes, passwordBytes);//Symetric encryptor object with current key and IV
            CryptoStreamMode mode = CryptoStreamMode.Write;

            MemoryStream memStream = new MemoryStream();
            CryptoStream cryptoStream = new CryptoStream(memStream, transform, mode);
            cryptoStream.Write(messageBytes, 0, messageBytes.Length);
            cryptoStream.FlushFinalBlock(); //Flush method can be called once inside each loop, for every loop we need to create new stream 
                                            // if we want to call Flush  method again, in another case will be a bug !!

            byte[] encryptedMessageBytes = new byte[memStream.Length];
            memStream.Position = 0;
            memStream.Read(encryptedMessageBytes, 0, encryptedMessageBytes.Length);

            string encryptedMessage = Convert.ToBase64String(encryptedMessageBytes); //Converts the value of encryptedMessage of 8-bit unsigned 
                                                                                     //integers to its equivalent string representation that is encoded with base-64 digits.
            return encryptedMessage;
        }
        public static string Decrypt(string encryptedMessage, string password)
        {

            byte[] encryptedMessageBytes = Convert.FromBase64String(encryptedMessage);
            byte[] passwordBytes = ASCIIEncoding.ASCII.GetBytes(password);

            DESCryptoServiceProvider provider = new DESCryptoServiceProvider();
            ICryptoTransform transform = provider.CreateDecryptor(passwordBytes, passwordBytes);
            CryptoStreamMode mode = CryptoStreamMode.Write;

            MemoryStream memStream = new MemoryStream();
            CryptoStream cryptoStream = new CryptoStream(memStream, transform, mode);
            cryptoStream.Write(encryptedMessageBytes, 0, encryptedMessageBytes.Length);
            cryptoStream.FlushFinalBlock();

            byte[] decryptedMessageBytes = new byte[memStream.Length];
            memStream.Position = 0;
            memStream.Read(decryptedMessageBytes, 0, decryptedMessageBytes.Length);

            string message = ASCIIEncoding.ASCII.GetString(decryptedMessageBytes);

            return message;
        }
        private void btnEnkriptimi_Click(object sender, EventArgs e)
        {
            try
            {
                if (txtUnecrypted.Text == "")
                {
                    MessageBox.Show("Ju lutem shtypni tekstin qe doni ta enkriptoni");
                }
                else if (txtPassword.Text == "")
                {
                    MessageBox.Show("Ju lutem shtypni passwordin per enkriptim");
                }
                else
                {
                    string unencrypted = txtUnecrypted.Text;
                    string password = txtPassword.Text;
                    txtEncrypted.Text = Encrypt(unencrypted, password);
                    MemoryStream ms = new MemoryStream(Encoding.UTF8.GetBytes(txtPassword.Text));
                }
            }
            catch (Exception eX)
            {
                MessageBox.Show(eX.Message);
            }
            CrackForma frmC = new CrackForma();
            frmC.formaKryesore = this;
        }
        private void btnSaveEncryptenText_Click(object sender, EventArgs e)
        {
            try
            {
                StreamWriter SaveEncryptedText = new StreamWriter("SaveEncryptedText.txt");
                SaveEncryptedText.Write(txtEncrypted.Text);
                MessageBox.Show("Encrypted text has been saved !");
                SaveEncryptedText.Close();     
            }
            catch (Exception eX)
            {
                MessageBox.Show(eX.Message);
            }
        }
        private void lblClose_Click(object sender, EventArgs e)
        {
            this.Hide();
        }

        private void lblMinimize_Click(object sender, EventArgs e)
        {
            this.WindowState = FormWindowState.Minimized;
        }
        private void button1_Click(object sender, EventArgs e)
        {
            CrackForma frmC = new CrackForma();
            frmC.formaKryesore = this;
            frmC.Show();
            this.Hide();
        }
    }
}

----------------------------------------------------------------------------------------------------
//formadekriptimi

using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using System.Windows.Forms;
using System.Security.Cryptography;
using System.IO;
using System.Diagnostics;

namespace ProjektiFinal_DEScrack_Siguri
{
    public partial class FormaDekriptimi : Form
    {
     
        public FormaDekriptimi()
        {
            InitializeComponent();
        }
        public static string Encrypt(string message, string password)
        {
            // Encode message and password
            byte[] messageBytes = ASCIIEncoding.ASCII.GetBytes(message);
            byte[] passwordBytes = ASCIIEncoding.ASCII.GetBytes(password);

            // Set encryption settings -- Use password for both key and init. vector
            DESCryptoServiceProvider provider = new DESCryptoServiceProvider();
            ICryptoTransform transform = provider.CreateEncryptor(passwordBytes, passwordBytes);
            CryptoStreamMode mode = CryptoStreamMode.Write;

            // Set up streams and encrypt
            MemoryStream memStream = new MemoryStream();
            CryptoStream cryptoStream = new CryptoStream(memStream, transform, mode);
            cryptoStream.Write(messageBytes, 0, messageBytes.Length);
            cryptoStream.FlushFinalBlock();

            // Read the encrypted message from the memory stream
            byte[] encryptedMessageBytes = new byte[memStream.Length];
            memStream.Position = 0;
            memStream.Read(encryptedMessageBytes, 0, encryptedMessageBytes.Length);

            // Encode the encrypted message as base64 string
            string encryptedMessage = Convert.ToBase64String(encryptedMessageBytes);

            return encryptedMessage;
        }
        public static string Decrypt(string encryptedMessage, string password)
        {
            // Convert encrypted message and password to bytes
            byte[] encryptedMessageBytes = Convert.FromBase64String(encryptedMessage);
            byte[] passwordBytes = ASCIIEncoding.ASCII.GetBytes(password);

            // Set encryption settings -- Use password for both key and init. vector
            DESCryptoServiceProvider provider = new DESCryptoServiceProvider();
            ICryptoTransform transform = provider.CreateDecryptor(passwordBytes, passwordBytes);
            CryptoStreamMode mode = CryptoStreamMode.Write;

            // Set up streams and decrypt
            MemoryStream memStream = new MemoryStream();
            CryptoStream cryptoStream = new CryptoStream(memStream, transform, mode);
            cryptoStream.Write(encryptedMessageBytes, 0, encryptedMessageBytes.Length);
            cryptoStream.FlushFinalBlock();

            // Read decrypted message from memory stream
            byte[] decryptedMessageBytes = new byte[memStream.Length];
            memStream.Position = 0;
            memStream.Read(decryptedMessageBytes, 0, decryptedMessageBytes.Length);

            // Encode deencrypted binary data to base64 string
            string message = ASCIIEncoding.ASCII.GetString(decryptedMessageBytes);


            return message;
        }

        private void btnDekripto_Click(object sender, EventArgs e)
        {
            try
            {
                if (txtPsw.Text == "" )
                {
                    MessageBox.Show("Ju lutem shtypeni passwordin per dekriptim (per te gjetur passwordin kliko butonin 'passwordi' ne te djathte) !");
                }
                else if ( txtEnc.Text == "")
                {
                    MessageBox.Show("Ju lutem shtypeni tekstin e enkriptuar (per te gjetur tekstin kliko butonin 'Enc Teskti' ne te djathte) !");
                }
                else
                {
                    txtDec.Text = Decrypt(txtEnc.Text, txtPsw.Text);
                }
            }
            catch (Exception eX)
            {

                MessageBox.Show(eX.Message);
            }
        }
        private void FormaDekriptimi_Load(object sender, EventArgs e)
        {
            FormaKryesore forma1 = new FormaKryesore(); 
        }
        private void btnRuaj(object sender, EventArgs e) //Passwordi button
        {
            try
            {
                //Opens the file which we use to save our enc passwords
                //Process.Start(@"C:\\SavePassword.txt");
                StreamReader sr = File.OpenText(@"SavePassword.txt");
                string src = sr.ReadLine();
                txtPsw.Text = src;
                sr.Close();

            }
            catch (Exception eX)
            {
                MessageBox.Show(eX.Message);
            }
        }
        private void btnEncPass_Click(object sender, EventArgs e)
        {
            try
            {
                StreamReader sr = File.OpenText(@"SaveEncryptedText.txt");
                string src = sr.ReadLine();
                txtEnc.Text = src;
                sr.Close();
                //Opens the file which we use to save our enc text
                //Process.Start(@"C:\\SaveEncryptedText.txt");
            }
            catch (Exception eX)
            {
                MessageBox.Show(eX.Message);
            }
        }
        private void lblClose_Click(object sender, EventArgs e)
        {
            this.Close();
        }
    }
}

------------------------------------------------------
//forma crack
using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using System.Windows.Forms;
using System.Security.Cryptography;
using System.IO;

namespace ProjektiFinal_DEScrack_Siguri
{
    public partial class CrackForma : Form
    {
       public FormaKryesore formaKryesore;
       private FormaDekriptimi Decriptionform;


        public CrackForma()
        {
            InitializeComponent();
        }
        
        private void CrackForma_Load(object sender, EventArgs e)
        {
            //formaKryesore = new FormaKryesore();
            //formaKryesore.Show(); 
        }
        private void btnKerko_Click(object sender, EventArgs e)
        {
            try
            {
                txtRezultati.Text = formaKryesore.txtPassword.Text;
                string pass = ((FormaKryesore)formaKryesore).txtPassword.Text;

                //String toSearch = txtRezultati.Text;
                string toSearch = pass;
                String pathSource = @"PasswordDictionary.txt";

                using (StreamReader sr = new StreamReader(pathSource))
                {
                    String line;
                    while ((line = sr.ReadLine()) != null)
                    {
                        if (line == toSearch)
                        {
                           // Console.ForegroundColor = ConsoleColor.Red;
                            txtRezultati.ForeColor = Color.Green;
                            //txtRezultati.Text = "Password is:  " + line.ToString();
                            txtRezultati.Text = line.ToString();
                            Decriptionform = new FormaDekriptimi();
                            //formaKryesore.Hide();
                            //Decriptionform.Show();
                            break;

                        }
                        else
                        {
                            txtRezultati.ForeColor = Color.Red;
                            txtRezultati.Text = "No match found !";
                            Decriptionform = new FormaDekriptimi();
                            Decriptionform.Close();
                        }
                    }
                }
            }
            catch (Exception eX)
            {
                MessageBox.Show(eX.Message);
            }
        }
     

        private void btnFajlli_Click(object sender, EventArgs e) //The button for readin whole file lines
        {
            try
            {
                string value1 = File.ReadAllText("PasswordDictionary.txt");
                txtFajlli.Text = value1;
            }
            catch (Exception eX)
            {
                MessageBox.Show(eX.Message);
            }
        }
        private void btnMbylle_Click(object sender, EventArgs e)
        {
           this.Close();          
        }
        private void button1_Click(object sender, EventArgs e) //Ruaj button
        {
            try
            {
                StreamWriter SavePassword = new StreamWriter("SavePassword.txt");
                MessageBox.Show("Passwordi eshte ruajtur !");
                SavePassword.Write(txtRezultati.Text);
                SavePassword.Close();
            }
            catch (Exception eX)
            {
                MessageBox.Show(eX.Message);
            }
        }

        private void pictureBox1_Click(object sender, EventArgs e)
        {

        }

        private void btnDekripto_Click(object sender, EventArgs e)
        {
            Decriptionform.Show();
        }
    }
}
-----------------------------------------------------------------------

//frm contact us

using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using System.Windows.Forms;

namespace ProjektiFinal_DEScrack_Siguri
{
    public partial class contactUs : Form
    {
        public contactUs()
        {
            InitializeComponent();
        }

        private void textBox1_TextChanged(object sender, EventArgs e)
        {

        }
    }
}

--------------------------------------------------------------------------------------
// frm prg info
using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using System.Windows.Forms;

namespace ProjektiFinal_DEScrack_Siguri
{
    public partial class prgInfo : Form
    {
        public prgInfo()
        {
            InitializeComponent();
        }

        private void textBox1_TextChanged(object sender, EventArgs e)
        {

        }
    }
}
