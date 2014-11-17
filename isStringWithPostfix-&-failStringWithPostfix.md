[StringWithPostfixTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/strings/StringWithPostfixTest.java):

	// 3rd - normal cases
	
	@Test
	public void testStringNullWithNullPrefixNoFail() {
		String referenceA = null;
		String postfix = null;
		{
			if(checker.isStringWithPostfix(this, referenceA, postfix))
			{
				failer.failStringWithPostfix(this, "referenceA");
			}
		}
		assertTrue("Expected referenceA & postfix to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	
	@Test
	public void testStringEmptyWithNullPrefixNoFail() {
		String referenceA = "";
		String postfix = null;
		{
			if(checker.isStringWithPostfix(this, referenceA, postfix))
			{
				failer.failStringWithPostfix(this, "referenceA");
			}
		}
		assertTrue("Expected referenceA & postfix to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	
	@Test
	public void testStringNonEmptyWithNullPrefixNoFail() {
		String referenceA = "okay";
		String postfix = null;
		{
			if(checker.isStringWithPostfix(this, referenceA, postfix))
			{
				failer.failStringWithPostfix(this, "referenceA");
			}
		}
		assertTrue("Expected referenceA & postfix to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	
	
	@Test
	public void testStringNullWithEmptyPrefixNoFail() {
		String referenceA = null;
		String postfix = "";
		{
			if(checker.isStringWithPostfix(this, referenceA, postfix))
			{
				failer.failStringWithPostfix(this, "referenceA");
			}
		}
		assertTrue("Expected referenceA & postfix to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	
	@Test(expected=FailFastException.class)
	public void testStringEmptyWithEmptyPrefixFail() {
		String referenceA = "";
		String postfix = "";
		try
		{
			if(checker.isStringWithPostfix(this, referenceA, postfix))
			{
				failer.failStringWithPostfix(this, "referenceA");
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
	public void testStringNonEmptyWithEmptyPrefixFail() {
		String referenceA = "okay";
		String postfix = "";
		try
		{
			if(checker.isStringWithPostfix(this, referenceA, postfix))
			{
				failer.failStringWithPostfix(this, "referenceA");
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
	public void testStringNonEmptyWithNonMatchingPrefixNoFail() {
		String referenceA = "okay";
		String postfix = "xyz";
		{
			if(checker.isStringWithPostfix(this, referenceA, postfix))
			{
				failer.failStringWithPostfix(this, "referenceA");
			}
		}
		assertTrue("Expected referenceA & postfix to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	
	@Test(expected=FailFastException.class)
	public void testStringNonEmptyWithMatchingPrefixFail() {
		String referenceA = "okay";
		String postfix = "y";
		try
		{
			if(checker.isStringWithPostfix(this, referenceA, postfix))
			{
				failer.failStringWithPostfix(this, "referenceA");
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
	public void testStringNonEmptyWithMatchingPrefixFailMessage() {
		String referenceA = "okay";
		String postfix = "ay";
		try
		{
			if(checker.isStringWithPostfix(this, referenceA, postfix))
			{
				failer.failStringWithPostfix(this, "referenceA", "Extra info goes here");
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
	public void testStringNonEmptyWithSelfPrefixFailMessage() {
		String referenceA = "okay";
		String postfix = referenceA;
		try
		{
			if(checker.isStringWithPostfix(this, referenceA, postfix))
			{
				failer.failStringWithPostfix(this, "referenceA", "Extra info goes here");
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

*StringWithPostfixTest.testStringEmptyWithEmptyPrefixFail: String 'referenceA'() has postfix().*

*StringWithPostfixTest.testStringNonEmptyWithMatchingPrefixFailMessage: String 'referenceA'(okay) has postfix(ay). Extra info goes here.*

*StringWithPostfixTest.testStringNonEmptyWithMatchingPrefixFail: String 'referenceA'(okay) has postfix(y).*

*StringWithPostfixTest.testStringNonEmptyWithSelfPrefixFailMessage: String 'referenceA'(okay) has postfix(okay). Extra info goes here.*

*StringWithPostfixTest.testStringNonEmptyWithEmptyPrefixFail: String 'referenceA'(okay) has postfix().*
