[StringMatchingTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/strings/StringMatchingTest.java):

	// 3rd - normal cases
	
	@Test
	public void testStringNullWithNullSubstringNoFail() {
		String referenceA = null;
		String regex = null;
		{
			if(checker.isStringMatching(this, referenceA, regex))
			{
				failer.failStringMatching(this, "referenceA");
			}
		}
		assertTrue("Expected referenceA & regex to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	
	@Test
	public void testStringEmptyWithNullSubstringNoFail() {
		String referenceA = "";
		String regex = null;
		{
			if(checker.isStringMatching(this, referenceA, regex))
			{
				failer.failStringMatching(this, "referenceA");
			}
		}
		assertTrue("Expected referenceA & regex to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	
	@Test
	public void testStringNonEmptyWithNullSubstringNoFail() {
		String referenceA = "okay";
		String regex = null;
		{
			if(checker.isStringMatching(this, referenceA, regex))
			{
				failer.failStringMatching(this, "referenceA");
			}
		}
		assertTrue("Expected referenceA & regex to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	
	
	@Test
	public void testStringNullWithEmptySubstringNoFail() {
		String referenceA = null;
		String regex = "";
		{
			if(checker.isStringMatching(this, referenceA, regex))
			{
				failer.failStringMatching(this, "referenceA");
			}
		}
		assertTrue("Expected referenceA & regex to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	
	@Test(expected=FailFastException.class)
	public void testStringEmptyWithEmptySubstringFail() {
		String referenceA = "";
		String regex = "";
		try
		{
			if(checker.isStringMatching(this, referenceA, regex))
			{
				failer.failStringMatching(this, "referenceA");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			System.out.println(failFastException.getMessage());
			throw failFastException;

		}
	}
	
	@Test
	public void testStringNonEmptyWithEmptySubstringNoFail() {
		String referenceA = "okay";
		String regex = "";
		{
			if(checker.isStringMatching(this, referenceA, regex))
			{
				failer.failStringMatching(this, "referenceA");
			}
		}
		assertTrue("Expected referenceA & regex to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	
	@Test
	public void testStringNonEmptyWithNonMatchingSubstringNoFail() {
		String referenceA = "okay";
		String regex = "[cayo]{4}";
		{
			if(checker.isStringMatching(this, referenceA, regex))
			{
				failer.failStringMatching(this, "referenceA");
			}
		}
		assertTrue("Expected referenceA & regex to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	
	@Test(expected=FailFastException.class)
	public void testStringNonEmptyWithMatchingPrefixFail() {
		String referenceA = "okay";
		String regex = "ok[ya]{2}";
		try
		{
			if(checker.isStringMatching(this, referenceA, regex))
			{
				failer.failStringMatching(this, "referenceA");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			System.out.println(failFastException.getMessage());
			throw failFastException;

		}
	}
	
	@Test(expected=FailFastException.class)
	public void testStringNonEmptyWithMatchingSubstringFailMessage() {
		String referenceA = "okay";
		String regex = "[kayo]{1}ka[kayo]{1}";
		try
		{
			if(checker.isStringMatching(this, referenceA, regex))
			{
				failer.failStringMatching(this, "referenceA", "Extra info goes here");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			System.out.println(failFastException.getMessage());
			throw failFastException;

		}
	}

	@Test(expected=FailFastException.class)
	public void testStringNonEmptyWithMatchingPostfixFail() {
		String referenceA = "okay";
		String regex = "[ko]{2}ay";
		try
		{
			if(checker.isStringMatching(this, referenceA, regex))
			{
				failer.failStringMatching(this, "referenceA");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			System.out.println(failFastException.getMessage());
			throw failFastException;

		}
	}
	
	@Test(expected=FailFastException.class)
	public void testStringNonEmptyWithSelfSubstringFailMessage() {
		String referenceA = "okay";
		String regex = referenceA;
		try
		{
			if(checker.isStringMatching(this, referenceA, regex))
			{
				failer.failStringMatching(this, "referenceA", "Extra info goes here");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			System.out.println(failFastException.getMessage());
			throw failFastException;

		}
	}

***

*StringMatchingTest.testStringNonEmptyWithMatchingPostfixFail: String 'referenceA'(okay) is a match([ko]{2}ay).*

*StringMatchingTest.testStringNonEmptyWithSelfSubstringFailMessage: String 'referenceA'(okay) is a match(okay). Extra info goes here.*

*StringMatchingTest.testStringNonEmptyWithMatchingSubstringFailMessage: String 'referenceA'(okay) is a match([kayo]{1}ka[kayo]{1}). Extra info goes here.*

*StringMatchingTest.testStringEmptyWithEmptySubstringFail: String 'referenceA'() is a match().*

*StringMatchingTest.testStringNonEmptyWithMatchingPrefixFail: String 'referenceA'(okay) is a match(ok[ya]{2}).*
