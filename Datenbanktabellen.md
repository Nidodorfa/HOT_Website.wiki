* HOT_USER: MITGLIED.ID;LOGIN;PASSWORD;Group.ID;Aktiv;
* HOT_LOG: ID;User.ID;Timestamp;
* HOT_USERGROUPS: Bezeichnung;Beschreibung;Aktiv
* HOT_MENUPUNKTE: Bezeichnung(DE/IT;MAX 10 Zeichen);user_ins;date_ins;user_upd;date_upd;Aktiv;
* HOT_ARTIKEL: ID;Titel(DE/IT);Menupunkt.ID;user_ins;date_ins;user_upd;date_upd;Aktiv;
* HOT_ELEMENTE: ID;Daten(Mediumblob);Element_typ.ID;Artikel.ID;Alternativtext(DE/IT evtl. Text vom link oder Bild);user_ins;date_ins;user_upd;date_upd;Aktiv;
* HOT_ELEMENTTYP:Bezeichnung;user_ins;date_ins;user_upd;date_upd;Aktiv
* HOT_MITGLIED:ID;Foto;V.Name;N.Name;Beitritt;Aktiv
* HOT_MITGLIED_FUNKTIONEN: Mitglied.ID;Funktion.ID;von;bis;
* HOT_FUNKTION:ID;Bezeichnung(IT/DE);