# Testing

Testing is done manually following a test checklist. [Download](https://iqsmail-my.sharepoint.com/:f:/g/personal/ricardlador_iqs_url_edu/ElOZw3YslWVCmmQuwYC1DqIBwiphy3tydEc5CgVizRipHQ?e=ZbOACF) 
the test videos and check the following items.

- [ ] Package ViMag ([info](./BuildInstruccions.md))
- [ ] Open ViMag
- [ ] Import multiple videos 
    - [ ] *Crane_01* 
    - [ ] *Speaker_00*
    - [ ] *Truss_00*
- [ ] Activate **slice mode** and approximately replicate these slices
    - [ ] Crane slice
    
    <img src="https://user-images.githubusercontent.com/25719985/203722173-bfea6dfe-9239-41b5-a111-c651efb9361e.png" width="600px"></img>

    - [ ] Speaker Left
    - [ ] Speaker Label 
    
    <img src="https://user-images.githubusercontent.com/25719985/203722089-a40e3c80-92e3-45c2-ad6b-394c4b4565e0.png" width="600px"></img>

    - [ ] Truss Top 
    
    <img src="https://user-images.githubusercontent.com/25719985/203722020-2894a255-3e8e-47c4-9ca3-4f00f037e882.png" width="600px"></img>

- [ ] Try to change slices names and color
- [ ] Compute the slices
- [ ] Post-process the results and check for correctness
    - [ ] Crane slice (0.225 Hz)
    - [ ] Speaker Left (20 Hz)
    - [ ] Speaker Label (20 Hz)
    - [ ] Truss Top (~ 14.8 Hz)
    
    <img src="https://user-images.githubusercontent.com/25719985/203725691-4490ef65-d695-4be2-b7f8-641c286abebe.png" width="600px"></img>
    
- [ ] Check **about** dialog (Help menu)
- [ ] **Save** the project
- [ ] Make a **new project**
- [ ] **Load** the previously saved project

*This checklist covers all the major features of ViMag and should always be used before commiting to master.*