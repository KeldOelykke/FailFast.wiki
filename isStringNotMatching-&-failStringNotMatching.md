[StringNotMatchingTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/strings/StringNotMatchingTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testStringNullWithNullSubstringNoFail() {
		String referenceA = null;
		String regex = null;
		try
		{
			if(checker.isStringNotMatching(this, referenceA, regex))
			{
				failer.failStringNotMatching(this, "referenceA");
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
	public void testStringEmptyWithNullSubstringFail() {
		String referenceA = "";
		String regex = null;
		try
		{
			if(checker.isStringNotMatching(this, referenceA, regex))
			{
				failer.failStringNotMatching(this, "referenceA");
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
	public void testStringNonEmptyWithNullSubstringFail() {
		String referenceA = "okay";
		String regex = null;
		try
		{
			if(checker.isStringNotMatching(this, referenceA, regex))
			{
				failer.failStringNotMatching(this, "referenceA");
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
	public void testStringNullWithEmptySubstringFail() {
		String referenceA = null;
		String regex = "";
		try
		{
			if(checker.isStringNotMatching(this, referenceA, regex))
			{
				failer.failStringNotMatching(this, "referenceA");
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
	public void testStringEmptyWithEmptySubstringNoFail() {
		String referenceA = "";
		String regex = "";
		{
			if(checker.isStringNotMatching(this, referenceA, regex))
			{
				failer.failStringNotMatching(this, "referenceA");
			}
		}
		assertTrue("Expected referenceA & regex to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	
	@Test(expected=FailFastException.class)
	public void testStringNonEmptyWithEmptySubstringFail() {
		String referenceA = "okay";
		String regex = "";
		try
		{
			if(checker.isStringNotMatching(this, referenceA, regex))
			{
				failer.failStringNotMatching(this, "referenceA");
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
	public void testStringNonEmptyWithNonMatchingSubstringFail() {
		String referenceA = "okay";
		String regex = "[cayo]{4}";
		try
		{
			if(checker.isStringNotMatching(this, referenceA, regex))
			{
				failer.failStringNotMatching(this, "referenceA");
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
	public void testStringNonEmptyWithMatchingPrefixFail() {
		String referenceA = "okay";
		String regex = "ok[ya]{2}";
		{
			if(checker.isStringNotMatching(this, referenceA, regex))
			{
				failer.failStringNotMatching(this, "referenceA");
			}
		}
		assertTrue("Expected referenceA & regex to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	
	@Test
	public void testStringNonEmptyWithMatchingSubstringNoFail() {
		String referenceA = "okay";
		String regex = "[kayo]{1}ka[kayo]{1}";
		{
			if(checker.isStringNotMatching(this, referenceA, regex))
			{
				failer.failStringNotMatching(this, "referenceA", "Extra info goes here");
			}
		}
		assertTrue("Expected referenceA & regex to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

	@Test
	public void testStringNonEmptyWithMatchingPostfixNoFail() {
		String referenceA = "okay";
		String regex = "[ko]{2}ay";
		{
			if(checker.isStringNotMatching(this, referenceA, regex))
			{
				failer.failStringNotMatching(this, "referenceA");
			}
		}
		assertTrue("Expected referenceA & regex to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	
	@Test
	public void testStringNonEmptyWithSelfSubstringNoFail() {
		String referenceA = "okay";
		String regex = referenceA;
		{
			if(checker.isStringNotMatching(this, referenceA, regex))
			{
				failer.failStringNotMatching(this, "referenceA", "Extra info goes here");
			}
		}
		assertTrue("Expected referenceA & regex to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*StringNotMatchingTest.testStringNonEmptyWithNullSubstringFail: String 'referenceA'(okay) is NOT a match(null).*

*StringNotMatchingTest.testStringNonEmptyWithEmptySubstringFail: String 'referenceA'(okay) is NOT a match().*

*StringNotMatchingTest.testStringEmptyWithNullSubstringFail: String 'referenceA'() is NOT a match(null).*

*StringNotMatchingTest.testStringNullWithEmptySubstringFail: String 'referenceA'(null) is NOT a match().*

*StringNotMatchingTest.testStringNullWithNullSubstringNoFail: String 'referenceA'(null) is NOT a match(null).*

*StringNotMatchingTest.testStringNonEmptyWithNonMatchingSubstringFail: String 'referenceA'(okay) is NOT a match([cayo]{4}).*

