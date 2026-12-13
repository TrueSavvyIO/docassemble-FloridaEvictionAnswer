<%
  defendant_name = defendant_first + (' ' + defendant_middle if defendant_middle else '') + ' ' + defendant_last
  # "I'm not sure" gets the same rent questions as nonpayment in the interview,
  # so it gets the same rent-related defenses here.
  rent_case = eviction_reason in ('nonpayment', 'unsure')
  # The interview only sets request_hearing to True for a rent case where the
  # user disputes the amount and asks for a hearing.
  hearing_requested = bool(request_hearing)
  defense_count = [0]
  def next_defense():
      defense_count[0] += 1
      return defense_count[0]
  def one_line(text):
      return ' '.join(str(text).split())
  # Major headings are bold, centered, and underlined. docassemble turns a
  # [BOLDCENTER] line into raw LaTeX for the PDF, so pandoc never parses inline
  # Markdown there; the RTF/DOCX path does. Emit the form each output needs.
  _in_pdf = current_context().inside_of in ('pandoc pdf', 'pandoc tex')
  def heading(text):
      if _in_pdf:
          return '[BOLDCENTER] \\underline{' + text + '}'
      return '[BOLDCENTER] [' + text + ']{.underline}'
  # Wording for the Certificate of Service, from the service_method question.
  service_method_text = {
      'Hand delivery': 'hand delivery',
      'U.S. Mail': 'U.S. Mail',
      'Florida Courts E-Filing Portal': 'the Florida Courts E-Filing Portal',
  }.get(service_method, service_method)

  # ---- COUNTERCLAIM (DRAFT pending attorney review, J. Mobley / CLS) ----
  # Structure follows CLS's own Answer, Affirmative Defenses and Counterclaim
  # pleading: General Allegations, then numbered Counts that each re-allege the
  # general allegations and end with their own WHEREFORE clause. Paragraphs are
  # numbered continuously through the counterclaim.
  cc = bool(include_counterclaim)
  cc_prohibited = cc and counterclaim_candidates['prohibited']
  cc_statutory = cc and counterclaim_candidates['statutory']
  cc_implied = cc and counterclaim_candidates['implied']
  cc_contract = cc and counterclaim_candidates['contract']
  cc_good_faith = cc and counterclaim_candidates['good_faith']
  cc_quiet = cc and counterclaim_candidates['quiet']
  _roman = ['I', 'II', 'III', 'IV', 'V', 'VI', 'VII', 'VIII']
  _count_n = [0]
  def next_count():
      _count_n[0] += 1
      return _roman[_count_n[0] - 1]
  _para_n = [0]
  def para():
      _para_n[0] += 1
      return '**' + str(_para_n[0]) + '.**'
  def reallege():
      last = _para_n[0]
      return para() + ' Defendant realleges paragraphs 1 through ' + str(last) + ' above and incorporates them by reference.'
  # The § 83.67 acts, in statutory language, keyed by the checklist labels.
  _pp_acts = {
      'Shut off utilities (water, power, heat)': 'causing, directly or indirectly, the termination or interruption of utility service furnished to the Premises',
      'Changed the locks or otherwise denied access': 'preventing Defendant from gaining reasonable access to the Premises, including by changing the locks or otherwise denying access',
      'Removed doors or other structural components': 'removing outside doors, locks, roof, walls, or windows of the Premises for a purpose other than maintenance, repair, or replacement',
      'Removed personal belongings': 'removing Defendant’s personal property from the Premises without legal authority',
  }
  pp_list = [_pp_acts[a] for a in landlord_pressure_tactics.true_values() if a in _pp_acts] if cc_prohibited else []
  _told_how = {
      'Text message': 'text message',
      'Email': 'email',
      'Letter': 'letter',
      'Tenant Portal/App': 'the tenant portal or app',
      'Verbally (in person or phone)': 'speaking with Plaintiff in person or by phone',
      'Other': 'other means',
  }
  def told_how_text():
      return _told_how.get(how_told_landlord, 'other means')
  def landlord_response_text():
      resp = landlord_response_to_complaint.true_values() if (home_has_repair_problems and told_landlord_about_problems) else []
      if 'They did nothing' in resp:
          s = 'Plaintiff did nothing to correct the conditions.'
      elif 'They fixed some things' in resp:
          s = 'Plaintiff corrected some of the conditions but failed to correct the remainder.'
      else:
          s = 'Plaintiff failed to adequately correct the conditions.'
      extra = ('**' + one_line(landlord_response_explanation).rstrip('.') + '**.') if (home_has_repair_problems and told_landlord_about_problems and landlord_response_explanation) else ''
      return s + (' ' + extra if extra else '')
  # Hard line break for pandoc (trailing backslash + newline); works in RTF and LaTeX.
  BR = '\\' + '\n'
  def address_lines():
      return BR.join(l.strip() for l in str(defendant_address).splitlines() if l.strip())
  def damages_sentence():
      s = 'As a direct and proximate result of Plaintiff’s conduct, Defendant has suffered damages'
      if cc and one_line(counterclaim_damages_description).strip():
          s += ', including: **' + one_line(counterclaim_damages_description).rstrip('.') + '**'
      s += '.'
      if cc and counterclaim_damages_amount:
          s += ' Defendant estimates these damages at ' + currency(counterclaim_damages_amount) + '.'
      return s
%>
[BOLDCENTER] ${ court_caption.upper() }

[BEGIN_CAPTION]

**${ plaintiff_name },**

Plaintiff(s),

vs.

**${ defendant_name },**

Defendant(s).

[VERTICAL_LINE]

CASE NO.: **${ case_number }**

[END_CAPTION]

${ heading(answer_title.upper()) }

**${ defendant_name }** files this ${ answer_title } in response to Plaintiff’s Complaint, and alleges as follows:

${ heading('Answer') }

Defendant, **${ defendant_name },** answers Plaintiff’s complaint as follows:

% for i in range(complaint_paragraph_count):
Defendant **${ 'denies' if paragraph_responses[i].response == 'deny' else 'admits' }** the allegations in **paragraph ${ i + 1 }**.

% endfor
Any allegation of the Complaint not specifically admitted above is denied.

Defendant demands recovery of attorney’s fees and costs under Fla. Stat. §§ 83.48 and 83.59 if Defendant prevails in this action.

${ heading('Affirmative Defenses') }

% if plaintiff_is_landlord == 'no':
[BOLDCENTER] Lack of Standing

**${ next_defense() }.** Plaintiff cannot prevail in this action because there does not exist a valid landlord/tenant relationship between the Plaintiff and Defendant. The person/entity listed as Plaintiff is not the landlord identified on Defendant’s lease agreement. The actual landlord on the lease is **${ actual_landlord_name }**. Since there is no landlord/tenant relationship between the Plaintiff and Defendant, this case must be dismissed.

% endif
% if business_or_person == 'business' and not lawyer_signed_court_papers:
[BOLDCENTER] Corporate Representation Requirement

**${ next_defense() }.** Plaintiff is a business entity, not a natural person. A corporation, unlike a natural person, cannot represent itself and cannot appear in a court of law without an attorney. Szteinbaum v. Kaes Inversiones y Valores, C.A., 476 So. 2d 247, 248 (Fla. 3d DCA 1989). This case should be dismissed.

% endif
% if not received_written_notice:
[BOLDCENTER] Lack of Proper Notice

**${ next_defense() }.** The failure to serve a proper, non-defective termination notice is a statutory condition precedent to the filing of an eviction lawsuit. See Fla. Stat. § 83.56. Plaintiff failed to provide Defendant with any written notice before filing this eviction action. A proper, non-defective termination notice was not provided to Defendant, and this case must be dismissed.

% endif
% if received_written_notice and (not notice_has_landlord_info or not notice_has_payment_instructions):
[BOLDCENTER] Defective Notice of Termination

**${ next_defense() }.** The purported notice of termination is defective and cannot terminate Defendant’s tenancy because: ${ "(a) It does not properly identify the landlord or property owner and contains no landlord’s/property owner’s address; " if not notice_has_landlord_info else "" }${ "(b) It fails to provide instructions on where and how to pay rent or surrender keys. " if not notice_has_payment_instructions else "" }The notice is legally insufficient to support this eviction action. Baker v. Clifford-Mathew Investment Company, 128 So. 827 (Fla. 1930).

% endif
% if flag_cares_act_violation:
[BOLDCENTER] CARES Act Violation

**${ next_defense() }.** Plaintiff failed to provide Defendant adequate notice as required by federal law. The federal Coronavirus Aid, Relief, and Economic Security Act (CARES Act), 15 U.S.C. § 9058, which took effect on March 27, 2020, imposed restrictions on evictions for “covered properties.” Defendant resides in a property that constitutes a “covered property” under the CARES Act as it participates in federal housing programs. The CARES Act requires that lessors of covered properties provide at least 30 days’ notice before requiring a tenant to vacate. The 30-day CARES Act notice requirement remains in effect. Sherwood Auburn LLC v. Pinzon, 521 P.3d 212 (Wash. Ct. App. 2022); Arvada Village Gardens LP v. Garate, 2023 WL 3444733 (Colo., 2023). Plaintiff provided Defendant with less than 30 days’ notice${ " (only " + notice_days_to_act + ")" if notice_days_to_act != 'Other' else "" } instead of the 30-day notice required by the CARES Act. This notice is inadequate. Newcastle Lake LLC v. Carmichael, 28 Fla. L. Weekly Supp. 854a (Fla. Miami-Dade Cty. 2020). This case must be dismissed.

% endif
% if rent_case and government_funding and landlord_demanded_full_rent:
[BOLDCENTER] Improper Rent Demand - Section 8

**${ next_defense() }.** Fla. Stat. § 83.43(6) defines rent as “the periodic payments due the landlord from the tenant for occupancy under a rental agreement and any other payments due the landlord as may be designated as rent in a written rental agreement.” A landlord’s notice for non-payment of rent must demand the precise amount of rent due from the tenant and failure to do so renders the notice defective and legally insufficient to support an action for eviction. Baker v. Clifford-Mathew Investment Company, 128 So. 827 (Fla. 1930); Peninsular Real Estate v. Granizo, 6 Fla. L. Weekly Supp. 292a (Fla. Dade Cty. 1999). For Section 8 tenants, the notice can only demand the tenant’s portion of the rent and cannot demand payment of the Housing Assistance Payment (HAP). 24 C.F.R. § 982.310(b); Koster v. Coronado, 16 Fla. L. Weekly Supp. 1073a (Fla. Miami-Dade Cty. 2009). Here, the monthly payment under the lease is **${ currency(personal_rent_share) }** as Defendant’s obligation and the balance is the Housing Assistance Payment (HAP). Plaintiff improperly demanded the full rent amount including the HAP payment. The Complaint and Notice demand more than what is legally owed to Plaintiff. This Complaint must be dismissed.

% endif
% if received_written_notice and not notice_amount_correct and notice_includes_nonrent_fees:
[BOLDCENTER] Improper Charges

**${ next_defense() }.** The amount claimed by Plaintiff includes unauthorized and disputed charges that are not “rent” under Florida law. An eviction action may not be based upon non-rent charges. Plaintiff’s notice demands non-rent charges in addition to rent${ ', and Plaintiff threatened eviction unless those charges were paid' if threatened_eviction_for_fees else '' }.${ ' **' + one_line(threatened_eviction_explanation).rstrip('.') + '**.' if (threatened_eviction_for_fees and one_line(threatened_eviction_explanation).strip()) else '' } These charges cannot form the basis for an eviction action.

% endif
% if how_received_papers in ('Mailed only', 'Taped to the door/posted only'):
[BOLDCENTER] Improper Service of Process

**${ next_defense() }.** Plaintiff failed to properly serve Defendant with process. ${ 'Service was attempted by mail only, which does not constitute proper service under Florida law.' if how_received_papers == 'Mailed only' else 'Service was attempted by posting only. Under Fla. Stat. § 48.183, service by posting is permitted only after at least two attempts at personal service, and a copy of the summons and complaint must also be mailed to Defendant. Posting alone does not constitute proper service under Florida law.' } Without proper service, this Court lacks personal jurisdiction over Defendant’s person and the case must be dismissed.

% endif
% if defense_repairs_withheld or home_has_repair_problems:
[BOLDCENTER] Breach of Warranty of Habitability

**${ next_defense() }.** Plaintiff has materially breached the warranty of habitability, which is a legal principle inherent in landlord-tenant law, which holds that landlords have a duty to keep the premises in a condition suitable for human habitation. This warranty is breached when the premises do not meet ordinary, normal standards one would reasonably expect of similar living quarters. Grant v. Thornton, 749 So.2d 529, 25 Fla. L. Weekly D26 (Fla. 2d DCA 1999). Fla. Stat. § 83.51 lists the landlord’s obligations to maintain the premises. The landlord must comply with local building, housing, and health codes, and maintain the structural components in good repair, plumbing in reasonable working condition, and ensure extermination of pests. Fla. Stat. § 83.60(1) provides that the tenant may defend upon the ground of material noncompliance with s. 83.51(1).

% if home_has_repair_problems:
Plaintiff materially failed to comply with § 83.51, Fla. Stat., by refusing to repair or remediate serious habitability issues, including: **${ one_line(repair_problems_description) }**

% endif
% if defense_repairs_withheld:
Specifically, Plaintiff has failed to repair the following: **${ one_line(repairs_withheld_explanation) }**

% endif
% if home_has_repair_problems and told_landlord_about_problems:
Despite repeated complaints by Defendant, including on **${ format_date(when_first_told_landlord, format='MMMM d, yyyy') }**, no meaningful remediation was provided.

% endif
% if defense_repairs_withheld and repairs_notice_sent:
Defendant provided written notice to Plaintiff as required by law, but Plaintiff failed to make the necessary repairs.

% endif
% if government_funding and home_has_repair_problems and told_landlord_about_problems and housing_authority_inspected in ('failed', 'failed_hap_terminated'):
The housing authority inspected the premises and determined that corrective action was required. The unit failed inspection${ ', and the Housing Assistance Payment (HAP) contract was terminated due to Plaintiff’s failure to maintain the property' if housing_authority_inspected == 'failed_hap_terminated' else '' }.

% endif
% if home_has_repair_problems and eviction_to_silence_complaints:
In retaliation for Defendant’s complaints, Plaintiff issued notices and filed this eviction action.

% endif
These conditions constitute a breach of the implied warranty of habitability. Defendant defends on the ground of material noncompliance with § 83.51. This case should be dismissed.

% endif
% if home_has_repair_problems and told_landlord_about_problems:
[BOLDCENTER] Breach of Contract

**${ next_defense() }.** Plaintiff and Defendant entered into a valid ${ 'written' if has_written_lease else 'oral' } lease agreement for the premises. Defendant has fully performed all duties required under the lease, other than those prevented by Plaintiff’s own failures. Plaintiff materially breached the lease agreement by refusing to maintain the premises in a safe and habitable condition, failing to remediate the following conditions: **${ one_line(repair_problems_description) }**

% if health_issues_from_conditions:
Defendant has suffered damages from these breaches, including health issues (**${ one_line(health_issues_explanation) }**), and exposure to unsafe living conditions.

% endif
Plaintiff now seeks to weaponize the eviction process to remove Defendant from their home rather than cure the unsafe conditions. This Court should not permit eviction to proceed where the landlord has breached their own contractual obligations first.

% endif
% if home_has_repair_problems and conditions_made_home_unusable:
[BOLDCENTER] Constructive Eviction

**${ next_defense() }.** The conditions in the premises substantially interfere with Defendant’s use and enjoyment of the property. The following conditions render portions of the home unusable or dangerous: **${ one_line(stopped_using_rooms_explanation) }**

% if stopped_paying_for_alternative_housing:
Due to these uninhabitable conditions, Defendant was forced to seek alternative housing at a cost of **${ currency(alternative_housing_explanation) }**.

% endif
Plaintiff’s failure to remedy habitability defects amounts to constructive eviction, barring the claim for possession.

% endif
% if landlord_evicting_as_punishment:
[BOLDCENTER] Retaliatory Eviction

**${ next_defense() }.** Fla. Stat. § 83.64(1) makes it unlawful for a landlord to bring or threaten an action for possession primarily in retaliation. Under Fla. Stat. § 83.64(2), evidence of retaliatory conduct may be raised as a defense in any action for possession. Pilver v. Lennox Realty Assoc., Ltd., 14 Fla. L. Weekly Supp. 349a (Fla. Hillsborough Cty. 2006). This eviction is retaliatory and violates Fla. Stat. § 83.64. Plaintiff initiated this action in response to Defendant’s exercise of legal rights.

% if eviction_shortly_after_complaint:
The eviction notice came specifically **${ one_line(time_between_complaint_and_eviction) }** after Defendant exercised their legal rights.

% endif
% if home_has_repair_problems and told_landlord_about_problems:
Defendant made good-faith complaints about the following conditions: **${ one_line(repair_problems_description) }**

% endif
% if landlord_threatened_eviction_for_promise_to_pay:
Plaintiff threatened eviction to force Defendant to sign a “Promise to Pay” for charges that were not part of normal rent.

% endif
Plaintiff’s claims are barred by § 83.64, Fla. Stat. This is textbook retaliation and this case should be summarily dismissed.

% endif
% if landlord_behavior_unsafe or landlord_forced_lease_changes or landlord_evicting_as_punishment:
[BOLDCENTER] Obligation of Good Faith and Fair Dealing

**${ next_defense() }.** Fla. Stat. § 83.44 imposes an obligation of good faith in the performance and enforcement of every rental agreement. Plaintiff has breached that duty of good faith by:

% if landlord_behavior_unsafe:
Engaging in conduct that made Defendant feel unsafe or stressed in their home${ ', including: **' + one_line(landlord_behavior_unsafe_explanation).rstrip('.') + '**' if one_line(landlord_behavior_unsafe_explanation).strip() else '' };

% endif
% if rent_case and refused_due_to_nonrent_fees:
Refusing to accept rent payments unless Defendant agreed to pay unauthorized fees;

% endif
% if received_written_notice and not notice_amount_correct and notice_includes_nonrent_fees:
Demanding non-rent charges and assessing improper penalties;

% endif
% if landlord_evicting_as_punishment:
Threatening eviction after good-faith maintenance complaints;

% endif
% if landlord_reserved_right_letter:
Reserving the unilateral right to terminate the tenancy while refusing to address serious habitability conditions;

% endif
% if landlord_forced_lease_changes:
Attempting to force Defendant to sign new agreements altering the lease terms.

% endif
Such conduct demonstrates Plaintiff’s lack of good faith in both performance and enforcement of the lease. Plaintiff’s breaches of the obligation of good faith and fair dealing bar them from recovering possession in this action.

% endif
% if landlord_entered_without_notice:
[BOLDCENTER] Breach of Covenant of Quiet Enjoyment

**${ next_defense() }.** The implied covenant of quiet enjoyment is a fundamental part of every lease, promising the tenant peaceable and quiet enjoyment of the leased premises. Church of Scientology of California v. Wade, 358 So.2d 885 (Fla. 2d DCA 1978). Plaintiff’s actions constitute a breach of Defendant’s covenant of quiet enjoyment, including: entering the premises in violation of Fla. Stat. § 83.53;

% if not landlord_gave_12hour_notice:
Failing to provide the required 24 hours’ notice before entry as mandated by Fla. Stat. § 83.53(2);

% endif
% if not entry_time_proper:
Entering the premises outside the permitted hours of 7:30 a.m. to 8:00 p.m. (specifically: **${ one_line(improper_entry_times) }**);

% endif
% if landlord_evicting_as_punishment:
Repeated eviction threats;

% endif
% if landlord_forced_lease_changes:
Coercion to sign agreements altering the lease;

% endif
% if received_written_notice and not notice_amount_correct and notice_includes_nonrent_fees:
Imposition of improper charges;

% endif
% if home_has_repair_problems:
Refusal to cure dangerous conditions.

% endif
Defendant has been deprived of the peaceful possession of their home. This case should be dismissed immediately.

% endif
% if landlord_entered_without_notice and (not landlord_gave_12hour_notice or not entry_time_proper):
[BOLDCENTER] Lack of Proper Notice of Entry

**${ next_defense() }.** Florida Statute § 83.53(2) specifically requires that a landlord must provide at least twenty-four (24) hours’ notice before entering a tenant’s dwelling for repairs, and such entry must occur between the hours of 7:30 a.m. and 8:00 p.m. Plaintiff failed to comply with this statutory requirement by:

% if not landlord_gave_12hour_notice:
Failing to provide at least 24 hours’ notice before entry;

% endif
% if not entry_time_proper:
Entering outside the permitted hours (specifically: **${ one_line(improper_entry_times) }**).

% endif
Plaintiff’s agents failed to provide proper statutory notice prior to entry, in violation of § 83.53(2), Fla. Stat.

% endif
% if rent_case and (landlord_accepted_rent_during_dispute or landlord_allowed_late_payment_before):
[BOLDCENTER] Waiver and Estoppel

**${ next_defense() }.** By accepting rent payments from Defendant${ ', and by failing to timely cure known defects despite notice,' if (home_has_repair_problems and told_landlord_about_problems) else ',' } Plaintiff has waived and is estopped from seeking possession on the grounds alleged in the Complaint.

% if landlord_allowed_late_payment_before:
Plaintiff has exhibited a pattern of accepting late rent payments throughout the tenancy, thereby waiving strict enforcement of rent payment deadlines.

% endif
% if landlord_accepted_rent_during_dispute:
Plaintiff accepted rent from Defendant after the dispute arose, thereby waiving their right to pursue eviction.

% endif
The Complaint must be dismissed.

% endif
% if defense_fair_housing:
[BOLDCENTER] Fair Housing Violations

**${ next_defense() }.** Plaintiff’s actions violate the Federal Fair Housing Act and the Florida Fair Housing Act.

% if fair_housing_basis['national_origin']:
% if born_outside_us and comfortable_language != 'English':
Plaintiff has discriminated against Defendant due to national origin and language. Defendant is in a protected class under the Fair Housing Act. Defendant was born in **${ country_of_birth }** and does not read, write, or speak English fluently. Defendant’s comfortable language is **${ comfortable_language }**. Defendant rates their ability to read and understand legal papers written in English as **${ english_reading_ability }** out of 5.

% endif
% if told_landlord_language_needs:
Defendant informed Plaintiff that they need documents in a language other than English to understand them.

% endif
% if past_communications_language != 'English':
All of Defendant’s communications to Plaintiff have been in **${ past_communications_language }**.

% endif
% if landlord_sent_spanish_before:
Plaintiff was aware of Defendant’s language needs, as Plaintiff has previously sent documents to Defendant in their preferred language.

% endif
% if received_written_notice and notice_language == 'English only' and str(comfortable_language).strip().lower() != 'english':
${ 'Despite this knowledge, ' if (told_landlord_language_needs or landlord_sent_spanish_before) else '' }Plaintiff failed to send the notice of non-payment in Defendant’s language and only sent it in English, which Defendant could not read.

% endif
% if not understood_notice_without_help:
Defendant did not understand the notice without assistance from others.

% endif
% if not landlord_offered_translation:
Plaintiff did not offer to explain the notice to Defendant in a language they understand.

% endif
% if believe_english_notice_intentional:
Defendant believes Plaintiff sent the notice in English specifically because they knew Defendant would not be able to read it in time to remedy the situation.

% endif
% endif
**${ one_line(fair_housing_explanation) }**

This constitutes discrimination in violation of federal and state fair housing laws.

% endif
% if other_defenses_any:
[BOLDCENTER] Additional Defenses

**${ next_defense() }.** **${ one_line(other_defenses_explanation) }**

% endif
% if cc:
${ heading('COUNTERCLAIM') }

Defendant, **${ defendant_name }**, files this Counterclaim against Plaintiff, **${ plaintiff_name }**, and alleges:

[BOLDCENTER] General Allegations

${ para() } This is an action for damages that do not exceed $50,000, exclusive of interest, costs, and attorney’s fees.

${ para() } Defendant, ${ defendant_name }, is a resident of ${ county_filed } County, Florida, and is otherwise sui juris.

${ para() } Plaintiff, ${ plaintiff_name }, is ${ 'a business entity' if business_or_person == 'business' else 'an individual' } that, at all times material to this action, rented to Defendant a residential dwelling unit located in ${ county_filed } County, Florida (the “Premises”).

${ para() } Defendant occupies the Premises under a ${ 'written lease' if has_written_lease else 'rental agreement' } with Plaintiff. The monthly rent for the Premises is ${ currency(monthly_rent) }. The tenancy is governed by Part II of Chapter 83, Florida Statutes.

% if home_has_repair_problems:
${ para() } During the tenancy, the Premises developed serious defects, including: **${ one_line(repair_problems_description).rstrip('.') }**.

% if told_landlord_about_problems:
${ para() } Defendant notified Plaintiff of these conditions, beginning on or about ${ format_date(when_first_told_landlord, format='MMMM d, yyyy') }, by ${ told_how_text() }, and gave Plaintiff a reasonable opportunity to correct them.

${ para() } ${ landlord_response_text() }

% endif
% if health_issues_from_conditions:
${ para() } The conditions caused health problems for Defendant and Defendant’s household, including: **${ one_line(health_issues_explanation).rstrip('.') }**.

% endif
% if conditions_made_home_unusable:
${ para() } The conditions made parts of the Premises unusable, including: **${ one_line(stopped_using_rooms_explanation).rstrip('.') }**.

% if stopped_paying_for_alternative_housing:
${ para() } Because the Premises were not safe to live in, Defendant was forced to obtain alternative housing at a cost of ${ currency(alternative_housing_explanation) }.${ ' **' + one_line(alternative_house_explanation).rstrip('.') + '**.' if one_line(alternative_house_explanation).strip() else '' }

% endif
% endif
% endif
% if cc_prohibited:
${ para() } Plaintiff, without legal authority, took the following actions against Defendant: ${ comma_and_list(pp_list) }.

${ para() } These actions occurred **${ one_line(prohibited_practices_when).rstrip('.') }**. Specifically: **${ one_line(prohibited_practices_harm).rstrip('.') }**.

% endif
% if landlord_behavior_unsafe:
${ para() } Plaintiff engaged in conduct that made Defendant feel unsafe or stressed in the Premises, including: **${ one_line(landlord_behavior_unsafe_explanation).rstrip('.') }**.

% endif
% if landlord_forced_lease_changes:
${ para() } Plaintiff pressured Defendant to sign new agreements altering the terms of the lease.

% endif
% if landlord_evicting_as_punishment:
${ para() } Plaintiff repeatedly threatened to evict Defendant${ ', and this action followed Defendant’s complaints by ' + one_line(time_between_complaint_and_eviction).rstrip('.') if eviction_shortly_after_complaint else '' }.

% endif
% if landlord_entered_without_notice:
${ para() } Plaintiff entered the Premises without the notice required by section 83.53(2), Florida Statutes${ ', and outside the hours permitted by that section (' + one_line(improper_entry_times).rstrip('.') + ')' if not entry_time_proper else '' }.

% endif
${ para() } ${ damages_sentence() }

% if cc_prohibited:
[BOLDCENTER] Count ${ next_count() } — Prohibited Practices (Fla. Stat. § 83.67)

${ reallege() }

${ para() } Section 83.67, Florida Statutes, prohibits a landlord of a dwelling unit governed by Part II of Chapter 83 from causing, directly or indirectly, the termination or interruption of any utility service furnished to the tenant; preventing the tenant from gaining reasonable access to the dwelling unit, including by changing the locks; removing the outside doors, locks, roof, walls, or windows of the unit except for maintenance, repair, or replacement; and removing the tenant’s personal property from the dwelling unit except as permitted by law.

${ para() } Plaintiff violated section 83.67 by ${ comma_and_list(pp_list) }.

${ para() } Under section 83.67(6), Florida Statutes, a landlord who violates that section is liable to the tenant for actual and consequential damages or three months’ rent, whichever is greater, and costs, including attorney’s fees. Three months’ rent for the Premises is ${ currency(monthly_rent * 3) }.

WHEREFORE, Defendant requests that this Court enter judgment in Defendant’s favor and against Plaintiff for actual and consequential damages or three months’ rent, whichever is greater, pursuant to section 83.67(6), Florida Statutes, together with costs, attorney’s fees, and such other relief as the Court deems just and proper.

% endif
% if cc_statutory:
[BOLDCENTER] Count ${ next_count() } — Breach of Statutory Duty to Maintain the Premises (Fla. Stat. § 83.51)

${ reallege() }

${ para() } Section 83.51(1), Florida Statutes, requires a landlord at all times during the tenancy to comply with the requirements of applicable building, housing, and health codes or, where there are no applicable codes, to maintain the roofs, windows, doors, floors, steps, porches, exterior walls, foundations, and all other structural components in good repair and capable of resisting normal forces and loads, and the plumbing in reasonable working condition. Section 83.51(2), Florida Statutes, further requires the landlord of a dwelling unit other than a single-family home or duplex, unless otherwise agreed in writing, to make reasonable provisions for the extermination of pests, locks and keys, the clean and safe condition of common areas, garbage removal, and functioning facilities for heat during winter, running water, and hot water.

${ para() } Plaintiff breached these statutory duties by failing to repair or remedy the conditions described above after notice from Defendant.

${ para() } ${ damages_sentence() }

WHEREFORE, Defendant requests that this Court enter judgment in Defendant’s favor and against Plaintiff for damages, together with costs and attorney’s fees pursuant to section 83.48, Florida Statutes, and such other relief as the Court deems just and proper.

% endif
% if cc_implied:
[BOLDCENTER] Count ${ next_count() } — Breach of Implied Warranty of Habitability

${ reallege() }

${ para() } Every residential lease in Florida carries an implied warranty that the landlord will deliver and maintain the premises in a condition fit for human habitation and meeting the ordinary, normal standards reasonably expected of similar living quarters.

${ para() } Plaintiff breached the implied warranty of habitability in that the conditions described above rendered the Premises unfit for habitation and below the standard reasonably expected of similar living quarters.

${ para() } ${ damages_sentence() }

WHEREFORE, Defendant requests that this Court enter judgment in Defendant’s favor and against Plaintiff for damages, together with costs and attorney’s fees pursuant to section 83.48, Florida Statutes, and such other relief as the Court deems just and proper.

% endif
% if cc_contract:
[BOLDCENTER] Count ${ next_count() } — Breach of Contractual Warranty of Habitability

${ reallege() }

${ para() } Under the written lease, Plaintiff agreed to provide Defendant with a residential dwelling for occupancy in exchange for rent. Implied in that agreement, and required by section 83.51, Florida Statutes, is Plaintiff’s obligation to maintain the Premises in a habitable condition.

${ para() } Plaintiff breached the lease by failing to maintain the Premises in a habitable condition, as described above.

${ para() } Defendant has performed all conditions precedent to bringing this claim, or those conditions have been waived or excused by Plaintiff’s breach.

${ para() } ${ damages_sentence() }

WHEREFORE, Defendant requests that this Court enter judgment in Defendant’s favor and against Plaintiff for damages, together with costs and attorney’s fees pursuant to section 83.48, Florida Statutes, and such other relief as the Court deems just and proper.

% endif
% if cc_good_faith:
[BOLDCENTER] Count ${ next_count() } — Breach of the Obligation of Good Faith (Fla. Stat. § 83.44)

${ reallege() }

${ para() } Section 83.44, Florida Statutes, provides: “Every rental agreement or duty within this part imposes an obligation of good faith in its performance or enforcement.”

${ para() } Plaintiff breached its obligation of good faith in the performance and enforcement of the rental agreement by the conduct described above${ ', including ' + comma_and_list(pp_list) if cc_prohibited else '' }.

${ para() } ${ damages_sentence() }

WHEREFORE, Defendant requests that this Court enter judgment in Defendant’s favor and against Plaintiff for damages, together with costs and attorney’s fees pursuant to section 83.48, Florida Statutes, and such other relief as the Court deems just and proper.

% endif
% if cc_quiet:
[BOLDCENTER] Count ${ next_count() } — Breach of the Covenant of Quiet Enjoyment

${ reallege() }

${ para() } Every lease carries an implied covenant that the landlord will not interfere with the tenant’s peaceable and quiet enjoyment of the leased premises. Church of Scientology of California v. Wade, 358 So. 2d 885 (Fla. 2d DCA 1978).

${ para() } Plaintiff breached the covenant of quiet enjoyment by ${ comma_and_list(([ 'entering the Premises without the notice required by section 83.53(2), Florida Statutes' ] if landlord_entered_without_notice else []) + pp_list) }.

${ para() } ${ damages_sentence() }

WHEREFORE, Defendant requests that this Court enter judgment in Defendant’s favor and against Plaintiff for damages, together with costs and attorney’s fees pursuant to section 83.48, Florida Statutes, and such other relief as the Court deems just and proper.

% endif
% endif
% if hearing_requested:
${ heading('MOTION TO DETERMINE RENT') }

Defendant moves this Court, pursuant to Fla. Stat. § 83.60(2), to determine the amount of rent to be paid into the Court Registry. The amount claimed by Plaintiff is incorrect because: **${ one_line(rent_amount_incorrect_explanation) }**

WHEREFORE, Defendant respectfully requests that this Court schedule a hearing to determine the correct amount of rent to be deposited with the Court Clerk.

% endif
% if case_decider == 'Jury':
${ heading('DEMAND FOR JURY TRIAL') }

Defendant hereby demands a jury trial in this matter pursuant to Article I, Section 22 of the Florida Constitution and Rule 1.430, Florida Rules of Civil Procedure.

% endif
WHEREFORE, Defendant respectfully requests that this Court dismiss Plaintiff’s Complaint with prejudice; ${ 'schedule a hearing to determine the correct amount of rent pursuant to Fla. Stat. § 83.60(2); ' if hearing_requested else '' }${ 'enter judgment for Defendant on the Counterclaim for damages, costs, and attorney’s fees; ' if cc else '' }award Defendant attorney’s fees and costs pursuant to Fla. Stat. §§ 83.48 and 83.59; and grant such other and further relief as the Court deems just and proper.

All of the statements made above are true to the best of my knowledge and belief.

Respectfully submitted,

\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

**${ defendant_name }**, Defendant, self-represented${ BR }${ address_lines() }${ BR }Telephone: ${ defendant_phone }${ (BR + 'Email: ' + defendant_email) if defendant_email else '' }

Date: \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

${ heading('CERTIFICATE OF SERVICE') }

I HEREBY CERTIFY that a true copy of the foregoing was sent by ${ service_method_text } to the Plaintiff${ ", Plaintiff’s counsel, " + law_firm + "," if lawyer_signed_court_papers and law_firm else "" } and all other interested parties on this \_\_\_\_\_ day of \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_, 20\_\_\_\_.

\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

**${ defendant_name }**

Defendant
