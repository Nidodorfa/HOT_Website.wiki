USER: ID;Mitglied.ID;Login;Password;Group.ID;Aktiv;
LOG: ID;User.ID;Timestamp;
USER_GROUPS: ID;Bezeichnung;Beschreibung;Aktiv
MENUPUNKTE: ID;Bezeichnung(DE/IT;MAX 10 Zeichen);user_ins;date_ins;user_upd;date_upd;Aktiv;
ARTIKEL: ID;Titel(DE/IT);Menupunkt.ID;user_ins;date_ins;user_upd;date_upd;Aktiv;
ELEMENTE: ID;Daten(Mediumblob);Element_typ.ID;Alternativtext(DE/IT evtl. Text vom link oder Bild);user_ins;date_ins;user_upd;date_upd;Aktiv;
ELEMENTE_TYP:ID;Beschreibung;user_ins;date_ins;user_upd;date_upd;Aktiv
MITGLIEDER:ID;Foto;V.Name;N.Name;Beitritt;Funktion.ID;Aktiv
MITGLIED_FUNKTIONEN: Mitglied.ID;Funktion.ID;von;bis;
FUNKTIONEN:ID;Bezeichnung(IT/DE);