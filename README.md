# z-boson-cms-open-data
Reconstructing the Z boson mass peak from CMS dimuon events
Z boson from CMS Open Data

Reconstructing the Z boson from pairs of muons recorded by the CMS experiment at the LHC in 2011.

Status: in progress

The idea

A Z boson decays too quickly to be seen directly, but it sometimes decays into two muons. Combining the energy and momentum of the two muons gives the mass of whatever produced them. Plotting that mass for many events should show a peak near 91 GeV.

Data

Dimuon_DoubleMu.csv from the CERN Open Data portal, record 545. CERN provides this file for education and says it is not suitable for a full physics analysis, so the result here is a demonstration and not a precision measurement.

Plan
[ ] Load the data and check it
[ ] Calculate the invariant mass and compare it with the value in the file
[ ] Select opposite-charge muon pairs and plot the mass spectrum
[ ] Fit the Z peak, including the background
[ ] Compare the result with the accepted mass and discuss the uncertainties
