### Gramma.BetaImport
This is a simple library to convert ASCII strings containing "beta code"-encoded ancient Greek texts to Unicode. Both composing and precombined diacritics are supported.

These two converters are derived from the abstract `BetaConverter`, named `ComposingDiacriticsBetaConverter` and `PrecombinedDiacriticsBetaConverter` respectively. They can be combined with `BetaReader`, a descendant of the .NET standard `TextReader` for text streaming scenarios. As a simple example, the following WPF code fragment uses a file dialog to open a beta code file and place its contents in a text box:

			var dialog = new Microsoft.Win32.OpenFileDialog();

			dialog.DefaultExt = ".txt";
			dialog.Filter = "Text documents|*.txt";

			if (dialog.ShowDialog(this) == true)
			{
				using (Stream inputStream = dialog.OpenFile())
				{
					using (BetaReader betaReader = new BetaReader(inputStream, new PrecombinedDiacriticsBetaConverter()))
					//using (BetaReader betaReader = new BetaReader(inputStream, new ComposingDiacriticsBetaConverter()))
					{
						fileTextBox.Text = dialog.FileName;
						contentTextBox.ScrollToHome();
						contentTextBox.Text = betaReader.ReadToEnd();
					}
				}
			}




