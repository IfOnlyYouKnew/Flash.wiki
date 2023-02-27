The Below Preview Should Help You Implement and Install the Flash.OCX via C# Visual Studio\n\r<p />
`
// Snippet Below


private async void installP_Click(object sender, EventArgs e)
        {
            curActivity.Text = " Installing...";

            string directory = Environment.GetFolderPath(Environment.SpecialFolder.ApplicationData)+ @"\FFTemp\Flash.reg";
            try { Directory.CreateDirectory(Environment.GetFolderPath(Environment.SpecialFolder.ApplicationData) + @"\FFTemp\"); }
            catch { }
            File.WriteAllText(directory, "Windows Registry Editor Version 5.00 \n\n[HKEY_LOCAL_MACHINE\\SOFTWARE\\WOW6432Node\\Macromedia]\n\n[HKEY_LOCAL_MACHINE\\SOFTWARE\\WOW6432Node\\Macromedia\\FlashPlayer]\n\"CurrentVersion\"=\"32,0,0,255\"\n\n[HKEY_LOCAL_MACHINE\\SOFTWARE\\WOW6432Node\\Macromedia\\FlashPlayer\\SafeVersions]\n\"6.0\"=dword:ffffffff\n\"7.0\"=dword:ffffffff\n\"8.0\"=dword:ffffffff\n\"9.0\"=dword:ffffffff\n\"10.0\"=dword:ffffffff\n\"11.0\"=dword:ffffffff\n\"12.0\"=dword:ffffffff\n\"13.0\"=dword:ffffffff\n\"14.0\"=dword:ffffffff\n\"15.0\"=dword:ffffffff\n\"16.0\"=dword:ffffffff\n\"17.0\"=dword:ffffffff\n\"18.0\"=dword:ffffffff\n\"19.0\"=dword:ffffffff\n\"20.0\"=dword:ffffffff\n\"21.0\"=dword:ffffffff\n\"22.0\"=dword:ffffffff\n\"23.0\"=dword:ffffffff\n\"24.0\"=dword:ffffffff\n\"25.0\"=dword:ffffffff\n\"26.0\"=dword:ffffffff\n\"27.0\"=dword:ffffffff\n\"28.0\"=dword:ffffffff\n\"29.0\"=dword:ffffffff\n\"30.0\"=dword:ffffffff\n\"31.0\"=dword:ffffffff\n\"32.0\"=dword:000000ff\n");
            await Task.Delay(400);
            //MessageBox.Show(Environment.GetFolderPath(Environment.SpecialFolder.ApplicationData) + @"\Flash.reg");

            Process regeditProcess = Process.Start("regedit.exe", "/s \"" + directory + "\"");
            regeditProcess.WaitForExit();
            File.WriteAllBytes(Environment.GetFolderPath(Environment.SpecialFolder.ApplicationData) + @"\FFTemp\Flash.ocx", Properties.Resources.Flash);
            await Task.Delay(400);
            curActivity.Text = " Please wait...";
            try
            {
                Directory.CreateDirectory("C:\\Windows\\SysWOW64\\Macromed");
            }
            catch
            {
                int num2 = (int)MessageBox.Show("The Macromedia directory already exist, in which case just continue... or something went wrong with your install/permissions.");
            }
            try
            {
                File.Move(Environment.GetFolderPath(Environment.SpecialFolder.ApplicationData) + @"\FFTemp\Flash.ocx", "C:\\Windows\\SysWOW64\\Macromed\\Flash.ocx");
            }
            catch
            {
                int num3 = (int)MessageBox.Show("It seems another Flash file already exist and or the program failed to reach the directory.");
            }
            Process process = new Process();
            process.StartInfo.FileName = "cmd.exe";
            process.StartInfo.CreateNoWindow = true;
            process.StartInfo.RedirectStandardInput = true;
            process.StartInfo.RedirectStandardOutput = true;
            process.StartInfo.UseShellExecute = false;
            process.Start();
            process.StandardInput.WriteLine("regsvr32 \"C:\\Windows\\SysWOW64\\Macromed\\Flash.ocx\"");
            process.StandardInput.Flush();
            process.StandardInput.Close();
            process.WaitForExit();
            curActivity.Text = "Cleaning Up...";
            File.Delete(Environment.GetFolderPath(Environment.SpecialFolder.ApplicationData) + @"\FFTemp\Flash.reg");
            File.Delete(Environment.GetFolderPath(Environment.SpecialFolder.ApplicationData) + @"\FFTemp\Flash.ocx");
            Directory.Delete(Environment.GetFolderPath(Environment.SpecialFolder.ApplicationData) + @"\FFTemp");
            await Task.Delay(400);
            curActivity.Text = "Complete!";//process.StandardOutput.ReadToEnd();
        }
        public void install_hover(object sender, EventArgs e) { installP.Image = Properties.Resources.Install_lit; }
        public void install_exit(object sender, EventArgs e) { installP.Image = Properties.Resources.Install_nlit; }

        private async void uninstallP_Click(object sender, EventArgs e)
        {
            curActivity.Text = "Uninstalling...";
            Process process = new Process();
            process.StartInfo.FileName = "cmd.exe";
            process.StartInfo.CreateNoWindow = true;
            process.StartInfo.RedirectStandardInput = true;
            process.StartInfo.RedirectStandardOutput = true;
            process.StartInfo.UseShellExecute = false;
            process.Start();
            process.StandardInput.WriteLine("regsvr32 /U \"C:\\Windows\\SysWOW64\\Macromed\\Flash.ocx\"");
            process.StandardInput.Flush();
            process.StandardInput.Close();
            process.WaitForExit();
            await Task.Delay(500);
            try { Registry.LocalMachine.DeleteSubKeyTree(@"SOFTWARE\WOW6432Node\Macromedia\"); }
            catch { }           
            curActivity.Text = "Uninstalled.";
            try { File.Delete("C:\\Windows\\SysWOW64\\Macromed\\Flash.ocx"); }
            catch { MessageBox.Show("Due to restrictions on the OCX, This program cannot delete the file.\nIf you wish to delete the file & ensure Flash can no longer run...\nDownload this software: https://emcosoftware.com/unlock-it \n\nStep One: Head to \"C:\\Windows\\SysWOW64\\Macromed\"\n\nStep Two: Drag Flash.ocx into EMCO Unlock its' Panel\n\nStep Three: Choose Unlock and wait for Unlock.\n\nStep Four: Delete the file.\n\nDone!\n\nThis may not always be required but was for me initially."); }
            
        }

`