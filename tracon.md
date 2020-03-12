<?xml version="1.0"?>
<rdf:RDF xmlns="http://www.semanticweb.org/imac/ontologies/2020/0/untitled-ontology-3#"
     xml:base="http://www.semanticweb.org/imac/ontologies/2020/0/untitled-ontology-3"
     xmlns:owl="http://www.w3.org/2002/07/owl#"
     xmlns:rdf="http://www.w3.org/1999/02/22-rdf-syntax-ns#"
     xmlns:xml="http://www.w3.org/XML/1998/namespace"
     xmlns:xsd="http://www.w3.org/2001/XMLSchema#"
     xmlns:rdfs="http://www.w3.org/2000/01/rdf-schema#"
     xmlns:TrAcOn="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#">
    <owl:Ontology rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn">
        <rdfs:label rdf:resource="http://www.w3.org/2002/07/owl#Thing"/>
    </owl:Ontology>
    


    <!-- 
    ///////////////////////////////////////////////////////////////////////////////////////
    //
    // Object Properties
    //
    ///////////////////////////////////////////////////////////////////////////////////////
     -->

    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#belongs -->

    <owl:ObjectProperty rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#belongs">
        <rdfs:domain rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Traffic_Policeman"/>
        <rdfs:range rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Brigade"/>
    </owl:ObjectProperty>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#causes -->

    <owl:ObjectProperty rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#causes">
        <rdfs:domain rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Accident"/>
        <rdfs:range rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Victim"/>
    </owl:ObjectProperty>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#commits -->

    <owl:ObjectProperty rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#commits">
        <rdfs:domain rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Driver"/>
        <rdfs:range rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Infringement"/>
    </owl:ObjectProperty>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#contains -->

    <owl:ObjectProperty rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#contains">
        <rdfs:domain rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Vehicle"/>
        <rdfs:range rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Passenger"/>
    </owl:ObjectProperty>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#engender -->

    <owl:ObjectProperty rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#engender">
        <rdfs:domain rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Accident"/>
        <rdfs:range rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Damage"/>
    </owl:ObjectProperty>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#evacuated -->

    <owl:ObjectProperty rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#evacuated">
        <rdfs:domain rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Victim"/>
        <rdfs:range rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Health_Structure"/>
    </owl:ObjectProperty>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#has -->

    <owl:ObjectProperty rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#has">
        <rdfs:domain rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Driver"/>
        <rdfs:range rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#License"/>
    </owl:ObjectProperty>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#having -->

    <owl:ObjectProperty rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#having">
        <rdfs:domain rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Infrastructure"/>
        <rdfs:range rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Traffic_Conditions"/>
    </owl:ObjectProperty>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#involves -->

    <owl:ObjectProperty rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#involves">
        <rdfs:domain rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Accident"/>
        <rdfs:range rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Vehicle"/>
    </owl:ObjectProperty>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#is_driven_by -->

    <owl:ObjectProperty rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#is_driven_by">
        <rdfs:domain rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Vehicle"/>
        <rdfs:range rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Driver"/>
    </owl:ObjectProperty>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#is_noted_by -->

    <owl:ObjectProperty rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#is_noted_by">
        <rdfs:domain rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Accident"/>
        <rdfs:range rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Traffic_Policeman"/>
    </owl:ObjectProperty>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#occurred_during -->

    <owl:ObjectProperty rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#occurred_during">
        <rdfs:domain rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Accident"/>
        <rdfs:range rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Period"/>
    </owl:ObjectProperty>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#occurred_under -->

    <owl:ObjectProperty rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#occurred_under">
        <rdfs:domain rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Accident"/>
        <rdfs:range rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Weather_Conditions"/>
    </owl:ObjectProperty>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#occurs_in_front_of -->

    <owl:ObjectProperty rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#occurs_in_front_of">
        <rdfs:domain rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Accident"/>
        <rdfs:range rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Witness"/>
    </owl:ObjectProperty>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#takesPlace -->

    <owl:ObjectProperty rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#takesPlace">
        <rdfs:domain rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Accident"/>
        <rdfs:range rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Infrastructure"/>
    </owl:ObjectProperty>
    


    <!-- 
    ///////////////////////////////////////////////////////////////////////////////////////
    //
    // Data properties
    //
    ///////////////////////////////////////////////////////////////////////////////////////
     -->

    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#address -->

    <owl:DatatypeProperty rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#address">
        <rdfs:domain rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Person"/>
        <rdfs:range rdf:resource="http://www.w3.org/2001/XMLSchema#string"/>
    </owl:DatatypeProperty>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#age -->

    <owl:DatatypeProperty rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#age">
        <rdfs:domain rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Person"/>
        <rdfs:range rdf:resource="http://www.w3.org/2001/XMLSchema#int"/>
    </owl:DatatypeProperty>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#category -->

    <owl:DatatypeProperty rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#category">
        <rdfs:domain rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#License"/>
        <rdfs:range rdf:resource="http://www.w3.org/2001/XMLSchema#string"/>
    </owl:DatatypeProperty>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#city -->

    <owl:DatatypeProperty rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#city">
        <rdfs:domain rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Infrastructure"/>
        <rdfs:range rdf:resource="http://www.w3.org/2001/XMLSchema#string"/>
    </owl:DatatypeProperty>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#delivery_year -->

    <owl:DatatypeProperty rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#delivery_year">
        <rdfs:domain rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#License"/>
        <rdfs:range rdf:resource="http://www.w3.org/2001/XMLSchema#int"/>
    </owl:DatatypeProperty>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#description -->

    <owl:DatatypeProperty rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#description">
        <rdfs:domain rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Accident"/>
        <rdfs:range rdf:resource="http://www.w3.org/2001/XMLSchema#string"/>
    </owl:DatatypeProperty>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#duration -->

    <owl:DatatypeProperty rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#duration">
        <rdfs:domain rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#License"/>
        <rdfs:range rdf:resource="http://www.w3.org/2001/XMLSchema#int"/>
    </owl:DatatypeProperty>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#end_coordinates -->

    <owl:DatatypeProperty rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#end_coordinates">
        <rdfs:domain rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Infrastructure"/>
        <rdfs:range rdf:resource="http://www.w3.org/2001/XMLSchema#decimal"/>
    </owl:DatatypeProperty>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#end_time -->

    <owl:DatatypeProperty rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#end_time">
        <rdfs:domain rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Period"/>
        <rdfs:range rdf:resource="http://www.w3.org/2001/XMLSchema#dateTime"/>
    </owl:DatatypeProperty>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#gender -->

    <owl:DatatypeProperty rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#gender">
        <rdfs:domain rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Person"/>
        <rdfs:range rdf:resource="http://www.w3.org/2001/XMLSchema#string"/>
    </owl:DatatypeProperty>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#humidity -->

    <owl:DatatypeProperty rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#humidity">
        <rdfs:domain rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Weather_Conditions"/>
        <rdfs:range rdf:resource="http://www.w3.org/2001/XMLSchema#decimal"/>
    </owl:DatatypeProperty>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#latitude -->

    <owl:DatatypeProperty rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#latitude">
        <rdfs:domain rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Accident"/>
        <rdfs:range rdf:resource="http://www.w3.org/2001/XMLSchema#decimal"/>
    </owl:DatatypeProperty>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#length -->

    <owl:DatatypeProperty rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#length">
        <rdfs:domain>
            <owl:Class>
                <owl:unionOf rdf:parseType="Collection">
                    <rdf:Description rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Road"/>
                    <rdf:Description rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Tunnel"/>
                </owl:unionOf>
            </owl:Class>
        </rdfs:domain>
        <rdfs:range rdf:resource="http://www.w3.org/2001/XMLSchema#decimal"/>
    </owl:DatatypeProperty>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#location -->

    <owl:DatatypeProperty rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#location">
        <rdfs:domain rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Health_Structure"/>
        <rdfs:range rdf:resource="http://www.w3.org/2001/XMLSchema#string"/>
    </owl:DatatypeProperty>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#longitude -->

    <owl:DatatypeProperty rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#longitude">
        <rdfs:domain rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Accident"/>
        <rdfs:range rdf:resource="http://www.w3.org/2001/XMLSchema#decimal"/>
    </owl:DatatypeProperty>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#number_of_dead -->

    <owl:DatatypeProperty rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#number_of_dead">
        <rdfs:domain rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Fatal_accident"/>
        <rdfs:range rdf:resource="http://www.w3.org/2001/XMLSchema#int"/>
    </owl:DatatypeProperty>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#number_of_injured -->

    <owl:DatatypeProperty rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#number_of_injured">
        <rdfs:domain>
            <owl:Class>
                <owl:unionOf rdf:parseType="Collection">
                    <rdf:Description rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Fatal_accident"/>
                    <rdf:Description rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Non_Fatal_accident"/>
                </owl:unionOf>
            </owl:Class>
        </rdfs:domain>
        <rdfs:range rdf:resource="http://www.w3.org/2001/XMLSchema#int"/>
    </owl:DatatypeProperty>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#place -->

    <owl:DatatypeProperty rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#place">
        <rdfs:domain rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Accident"/>
        <rdfs:range rdf:resource="http://www.w3.org/2001/XMLSchema#string"/>
    </owl:DatatypeProperty>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#precipitation -->

    <owl:DatatypeProperty rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#precipitation">
        <rdfs:domain rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Weather_Conditions"/>
        <rdfs:range rdf:resource="http://www.w3.org/2001/XMLSchema#decimal"/>
    </owl:DatatypeProperty>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#pressure -->

    <owl:DatatypeProperty rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#pressure">
        <rdfs:domain rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Weather_Conditions"/>
        <rdfs:range rdf:resource="http://www.w3.org/2001/XMLSchema#decimal"/>
    </owl:DatatypeProperty>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#start_coordinates -->

    <owl:DatatypeProperty rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#start_coordinates">
        <rdfs:domain rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Infrastructure"/>
        <rdfs:range rdf:resource="http://www.w3.org/2001/XMLSchema#decimal"/>
    </owl:DatatypeProperty>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#start_time -->

    <owl:DatatypeProperty rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#start_time">
        <rdfs:domain rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Period"/>
        <rdfs:range rdf:resource="http://www.w3.org/2001/XMLSchema#dateTime"/>
    </owl:DatatypeProperty>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#temperature -->

    <owl:DatatypeProperty rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#temperature">
        <rdfs:domain rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Weather_Conditions"/>
        <rdfs:range rdf:resource="http://www.w3.org/2001/XMLSchema#decimal"/>
    </owl:DatatypeProperty>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#visibility -->

    <owl:DatatypeProperty rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#visibility">
        <rdfs:domain rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Weather_Conditions"/>
        <rdfs:range rdf:resource="http://www.w3.org/2001/XMLSchema#string"/>
    </owl:DatatypeProperty>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#weather -->

    <owl:DatatypeProperty rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#weather">
        <rdfs:domain rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Weather_Conditions"/>
        <rdfs:range rdf:resource="http://www.w3.org/2001/XMLSchema#string"/>
    </owl:DatatypeProperty>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#wind_direction -->

    <owl:DatatypeProperty rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#wind_direction">
        <rdfs:domain rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Weather_Conditions"/>
        <rdfs:range rdf:resource="http://www.w3.org/2001/XMLSchema#string"/>
    </owl:DatatypeProperty>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#wind_speed -->

    <owl:DatatypeProperty rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#wind_speed">
        <rdfs:domain rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Weather_Conditions"/>
        <rdfs:range rdf:resource="http://www.w3.org/2001/XMLSchema#decimal"/>
    </owl:DatatypeProperty>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#wind_type -->

    <owl:DatatypeProperty rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#wind_type">
        <rdfs:domain rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Weather_Conditions"/>
        <rdfs:range rdf:resource="http://www.w3.org/2001/XMLSchema#string"/>
    </owl:DatatypeProperty>
    


    <!-- 
    ///////////////////////////////////////////////////////////////////////////////////////
    //
    // Classes
    //
    ///////////////////////////////////////////////////////////////////////////////////////
     -->

    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Accident -->

    <owl:Class rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Accident"/>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Ambulance -->

    <owl:Class rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Ambulance">
        <rdfs:subClassOf rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Specific_Vehicle"/>
    </owl:Class>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Army_Vehicle -->

    <owl:Class rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Army_Vehicle">
        <rdfs:subClassOf rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Specific_Vehicle"/>
    </owl:Class>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Artwork -->

    <owl:Class rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Artwork">
        <rdfs:subClassOf rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Tarred_Road"/>
        <rdfs:comment>A construction of great importance and size allowing to cross an obstacle on a road, rail or river communication channel (bridges, tunnels) but also a device for protection against the action of the earth or water (walls, covered trench, dike) and a transition system between several modes of transport (wharves and other port works).</rdfs:comment>
    </owl:Class>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Bicycle -->

    <owl:Class rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Bicycle">
        <rdfs:subClassOf rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Private_Vehicle"/>
    </owl:Class>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Brigade -->

    <owl:Class rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Brigade"/>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Bus -->

    <owl:Class rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Bus">
        <rdfs:subClassOf rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Public_Transport_Vehicle"/>
    </owl:Class>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Car -->

    <owl:Class rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Car">
        <rdfs:subClassOf rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Private_Vehicle"/>
    </owl:Class>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Commercial_Vehicle -->

    <owl:Class rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Commercial_Vehicle">
        <rdfs:subClassOf rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Vehicle"/>
    </owl:Class>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Covered_Truck -->

    <owl:Class rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Covered_Truck">
        <rdfs:subClassOf rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Industrial_Vehicle"/>
    </owl:Class>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Crossing -->

    <owl:Class rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Crossing">
        <rdfs:subClassOf rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Infrastructure"/>
    </owl:Class>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Damage -->

    <owl:Class rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Damage"/>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Departmental_Road -->

    <owl:Class rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Departmental_Road">
        <rdfs:subClassOf rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Tarred_Road"/>
    </owl:Class>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Deviation -->

    <owl:Class rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Deviation">
        <rdfs:subClassOf rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Tarred_Road"/>
    </owl:Class>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Driver -->

    <owl:Class rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Driver">
        <rdfs:subClassOf rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Person"/>
    </owl:Class>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Dump_Truck -->

    <owl:Class rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Dump_Truck">
        <rdfs:subClassOf rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Industrial_Vehicle"/>
    </owl:Class>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Express_Road -->

    <owl:Class rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Express_Road">
        <rdfs:subClassOf rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Tarred_Road"/>
    </owl:Class>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Fatal_accident -->

    <owl:Class rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Fatal_accident">
        <rdfs:subClassOf rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Accident"/>
        <rdfs:comment>Accident in which one or more people dead during the collusion or in the following days.</rdfs:comment>
    </owl:Class>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Fire_Truck -->

    <owl:Class rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Fire_Truck">
        <rdfs:subClassOf rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Specific_Vehicle"/>
    </owl:Class>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Gendarme -->

    <owl:Class rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Gendarme">
        <rdfs:subClassOf rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Traffic_Policeman"/>
    </owl:Class>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Government_Driver -->

    <owl:Class rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Government_Driver">
        <rdfs:subClassOf rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Professional_Driver"/>
    </owl:Class>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Health_Center -->

    <owl:Class rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Health_Center">
        <rdfs:subClassOf rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Health_Structure"/>
    </owl:Class>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Health_Post -->

    <owl:Class rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Health_Post">
        <rdfs:subClassOf rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Health_Structure"/>
    </owl:Class>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Health_Structure -->

    <owl:Class rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Health_Structure"/>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Highway -->

    <owl:Class rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Highway">
        <rdfs:subClassOf rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Tarred_Road"/>
    </owl:Class>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Highway_Ramps -->

    <owl:Class rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Highway_Ramps">
        <rdfs:subClassOf rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Tarred_Road"/>
    </owl:Class>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Hospital -->

    <owl:Class rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Hospital">
        <rdfs:subClassOf rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Health_Structure"/>
    </owl:Class>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Individual_Driver -->

    <owl:Class rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Individual_Driver">
        <rdfs:subClassOf rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Driver"/>
    </owl:Class>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Industrial_Vehicle -->

    <owl:Class rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Industrial_Vehicle">
        <rdfs:subClassOf rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Vehicle"/>
    </owl:Class>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Infrastructure -->

    <owl:Class rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Infrastructure"/>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Infringement -->

    <owl:Class rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Infringement"/>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Injured -->

    <owl:Class rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Injured">
        <rdfs:subClassOf rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Victim"/>
    </owl:Class>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Intersection -->

    <owl:Class rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Intersection">
        <rdfs:subClassOf rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Infrastructure"/>
    </owl:Class>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Killed -->

    <owl:Class rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Killed">
        <rdfs:subClassOf rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Victim"/>
    </owl:Class>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#License -->

    <owl:Class rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#License"/>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Lightly_injured -->

    <owl:Class rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Lightly_injured">
        <rdfs:subClassOf rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Injured"/>
    </owl:Class>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Material_Damage_Accident -->

    <owl:Class rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Material_Damage_Accident">
        <rdfs:subClassOf rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Accident"/>
        <rdfs:comment>Accident which caused only material damage to the vehicles involved or to the property of others.</rdfs:comment>
    </owl:Class>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Minibus -->

    <owl:Class rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Minibus">
        <rdfs:subClassOf rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Public_Transport_Vehicle"/>
    </owl:Class>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Motorcycle -->

    <owl:Class rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Motorcycle">
        <rdfs:subClassOf rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Private_Vehicle"/>
    </owl:Class>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Municipal_Road -->

    <owl:Class rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Municipal_Road">
        <rdfs:subClassOf rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Tarred_Road"/>
    </owl:Class>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#National_Road -->

    <owl:Class rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#National_Road">
        <rdfs:subClassOf rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Tarred_Road"/>
        <rdfs:comment>Roads open to all vehicles, except on some sections with expressway status.</rdfs:comment>
    </owl:Class>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#National_Road_Ramps -->

    <owl:Class rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#National_Road_Ramps">
        <rdfs:subClassOf rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Tarred_Road"/>
    </owl:Class>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Non_Fatal_accident -->

    <owl:Class rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Non_Fatal_accident">
        <rdfs:subClassOf rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Accident"/>
        <rdfs:comment>Accident in which one or more people have received
injuries not likely to cause death.</rdfs:comment>
    </owl:Class>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Non_Toll_Highway -->

    <owl:Class rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Non_Toll_Highway">
        <rdfs:subClassOf rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Highway"/>
    </owl:Class>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Passenger -->

    <owl:Class rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Passenger">
        <rdfs:subClassOf rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Person"/>
    </owl:Class>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Pedestrian -->

    <owl:Class rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Pedestrian">
        <rdfs:subClassOf rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Person"/>
    </owl:Class>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Period -->

    <owl:Class rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Period"/>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Person -->

    <owl:Class rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Person"/>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Pickup_Van -->

    <owl:Class rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Pickup_Van">
        <rdfs:subClassOf rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Commercial_Vehicle"/>
    </owl:Class>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Police_Officer -->

    <owl:Class rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Police_Officer">
        <rdfs:subClassOf rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Traffic_Policeman"/>
    </owl:Class>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Police_Vehicle -->

    <owl:Class rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Police_Vehicle">
        <rdfs:subClassOf rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Specific_Vehicle"/>
    </owl:Class>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Private_Road -->

    <owl:Class rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Private_Road">
        <rdfs:subClassOf rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Tarred_Road"/>
    </owl:Class>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Private_Vehicle -->

    <owl:Class rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Private_Vehicle">
        <rdfs:subClassOf rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Vehicle"/>
    </owl:Class>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Professional_Driver -->

    <owl:Class rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Professional_Driver">
        <rdfs:subClassOf rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Driver"/>
    </owl:Class>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Public_Transport_Driver -->

    <owl:Class rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Public_Transport_Driver">
        <rdfs:subClassOf rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Professional_Driver"/>
    </owl:Class>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Public_Transport_Vehicle -->

    <owl:Class rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Public_Transport_Vehicle">
        <rdfs:subClassOf rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Vehicle"/>
    </owl:Class>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Quad -->

    <owl:Class rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Quad">
        <rdfs:subClassOf rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Private_Vehicle"/>
    </owl:Class>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Regional_Road -->

    <owl:Class rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Regional_Road">
        <rdfs:subClassOf rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Tarred_Road"/>
    </owl:Class>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Road -->

    <owl:Class rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Road">
        <rdfs:subClassOf rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Infrastructure"/>
    </owl:Class>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Router_Truck -->

    <owl:Class rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Router_Truck">
        <rdfs:subClassOf rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Industrial_Vehicle"/>
    </owl:Class>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Scooter -->

    <owl:Class rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Scooter">
        <rdfs:subClassOf rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Private_Vehicle"/>
    </owl:Class>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Seriously_injured -->

    <owl:Class rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Seriously_injured">
        <rdfs:subClassOf rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Injured"/>
    </owl:Class>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Service_Driver -->

    <owl:Class rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Service_Driver">
        <rdfs:subClassOf rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Professional_Driver"/>
    </owl:Class>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Specific_Vehicle -->

    <owl:Class rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Specific_Vehicle">
        <rdfs:subClassOf rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Vehicle"/>
    </owl:Class>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Station -->

    <owl:Class rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Station">
        <rdfs:subClassOf rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Infrastructure"/>
    </owl:Class>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Stop -->

    <owl:Class rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Stop">
        <rdfs:subClassOf rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Infrastructure"/>
    </owl:Class>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Tanker -->

    <owl:Class rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Tanker">
        <rdfs:subClassOf rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Industrial_Vehicle"/>
    </owl:Class>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Tarred_Road -->

    <owl:Class rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Tarred_Road">
        <rdfs:subClassOf rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Road"/>
    </owl:Class>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Taxi -->

    <owl:Class rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Taxi">
        <rdfs:subClassOf rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Public_Transport_Vehicle"/>
    </owl:Class>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Toll_Highway -->

    <owl:Class rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Toll_Highway">
        <rdfs:subClassOf rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Highway"/>
    </owl:Class>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Tow_Truck -->

    <owl:Class rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Tow_Truck">
        <rdfs:subClassOf rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Specific_Vehicle"/>
    </owl:Class>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Tractor -->

    <owl:Class rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Tractor">
        <rdfs:subClassOf rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Industrial_Vehicle"/>
    </owl:Class>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Tractor_Trailer -->

    <owl:Class rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Tractor_Trailer">
        <rdfs:subClassOf rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Industrial_Vehicle"/>
    </owl:Class>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Traffic -->

    <owl:Class rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Traffic"/>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Traffic_Conditions -->

    <owl:Class rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Traffic_Conditions">
        <rdfs:subClassOf rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Traffic"/>
    </owl:Class>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Traffic_Lights -->

    <owl:Class rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Traffic_Lights">
        <rdfs:subClassOf rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Traffic"/>
    </owl:Class>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Traffic_Policeman -->

    <owl:Class rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Traffic_Policeman">
        <rdfs:subClassOf rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Person"/>
    </owl:Class>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Traffic_Rondabout -->

    <owl:Class rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Traffic_Rondabout">
        <rdfs:subClassOf rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Infrastructure"/>
    </owl:Class>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Traffic_Signs -->

    <owl:Class rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Traffic_Signs">
        <rdfs:subClassOf rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Traffic"/>
    </owl:Class>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Trailer -->

    <owl:Class rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Trailer">
        <rdfs:subClassOf rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Industrial_Vehicle"/>
    </owl:Class>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Tunnel -->

    <owl:Class rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Tunnel">
        <rdfs:subClassOf rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Infrastructure"/>
    </owl:Class>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Untarred_Road -->

    <owl:Class rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Untarred_Road">
        <rdfs:subClassOf rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Road"/>
    </owl:Class>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Van -->

    <owl:Class rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Van">
        <rdfs:subClassOf rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Commercial_Vehicle"/>
    </owl:Class>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Vehicle -->

    <owl:Class rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Vehicle"/>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Victim -->

    <owl:Class rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Victim"/>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Weather_Conditions -->

    <owl:Class rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Weather_Conditions"/>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Witness -->

    <owl:Class rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Witness">
        <rdfs:subClassOf rdf:resource="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#Person"/>
    </owl:Class>
    


    <!-- 
    ///////////////////////////////////////////////////////////////////////////////////////
    //
    // Individuals
    //
    ///////////////////////////////////////////////////////////////////////////////////////
     -->

    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#A1 -->

    <owl:NamedIndividual rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#A1">
        <TrAcOn:description>ERR</TrAcOn:description>
    </owl:NamedIndividual>
    


    <!-- http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#A1-1 -->

    <owl:NamedIndividual rdf:about="http://www.semanticweb.org/imac/ontologies/2020/0/TrAcOn#A1-1">
        <TrAcOn:description>rrr</TrAcOn:description>
        <TrAcOn:latitude rdf:datatype="http://www.w3.org/2001/XMLSchema#integer">33</TrAcOn:latitude>
        <TrAcOn:longitude rdf:datatype="http://www.w3.org/2001/XMLSchema#integer">23</TrAcOn:longitude>
        <TrAcOn:place>castors zig</TrAcOn:place>
    </owl:NamedIndividual>
</rdf:RDF>



<!-- Generated by the OWL API (version 4.5.9.2019-02-01T07:24:44Z) https://github.com/owlcs/owlapi -->


