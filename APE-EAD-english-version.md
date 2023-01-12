[[Swedish version|APE-EAD]]

# Archive records in APE EAD format

The APE EAD format has the the same basic structure as [[National Archives EAD|RA-EAD-english-version]], this page primarily addresses the differences.

## Volume

[Example file 1 (SE/ULA/10012/A I/2)](../../tree/main/docs/examples/data/ape-ead-volym-se-ula-10012-aI2.xml)

### Reference code

    <eadheader ...>
      <eadid countrycode="SE" mainagencycode="SE-ULA" identifier="SE-ULA-10012-A I-2">SE/ULA/10012/AI/2</eadid>
      ...
    </eadheader>

The actual reference code is **SE/ULA/10012/A I/1**, the blank space is omitted in the <eadid> element text content. Note also that the attributes **mainagencycode** and **identifier** have a strict definition in the XML schema, which means that the **"/"** in the National Archives reference codes are replaced by **"-"** in the value of these attributes. The attribute **identifier** is present in APE EAD, but not in National Archives EAD.
    
### General note
        
    <odd>
      <p>Med ortregister. Innehåller även längder över utflyttat tjänstefolk 1765-1771, 1773-1775 och uppbördslängd över "Åhrliga Påskepenningar af Alunda Sockns Ordinaira Soldater" 1753-1766.</p>
    </odd>

In APE EAD, General note is placed in the <odd> element, instead of <scopecontent>.
    
### Copyright license
    
    <userestrict encodinganalog="3.4.5" type="dao">
      <p>
        <extref xlink:href="https://creativecommons.org/publicdomain/zero/1.0/">CC0</extref>
      </p>
    </userestrict>
  
In APE EAD, copyright license is stated as a Creative Commons URI in the <userestrict> element.

### Link to the record in the National Archives search service

    <otherfindaid encodinganalog="3.4.5">
      <p>
        <extref xlink:href="https://sok.riksarkivet.se/arkiv/4MgUgjX9rH6cxG02H087k3">Post i NAD</extref>
      </p>
    </otherfindaid>
  
APE EAD includes a link to the presentation of the record in the National Archives search service.
  
### Image display link
        
    <did>
      ...
      <dao xlink:role="IMAGE" xlink:href="https://sok.riksarkivet.se/bildvisning/C0002788?partner=ape" />
      <dao xlink:role="MANIFEST" xlink:href="https://lbiiif.riksarkivet.se/arkis!C0002788/manifest" xlink:title="manifest" />
      <dao xlink:role="SERVICE" xlink:href="https://lbiiif.riksarkivet.se" xlink:title="service" xlink:arcrole="https://iiif.io/api/image/3/level1.json" />
    </did>
        
Links to the search service image display, IIIF manifest and IIIF service can be included in APE EAD, but not in National Archives EAD. Note that the IIIF manifest link is included only if the image has an explicit open license.
