[StringGreaterOrEqualsTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/strings/StringGreaterOrEqualsTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testComparableGreaterFailNoMessage() {
		String referenceA = "a.abe";
		String referenceB = "a.abd";
		try
		{
			if(checker.isStringGreaterOrEquals(this, referenceA, referenceB))
			{
				failer.failStringGreaterOrEquals(this, "referenceA", "referenceB");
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
	public void testComparableGreaterFailMessage() {
		String referenceA = "a.abd";
		String referenceB = "_a.abd";
		try
		{
			if(checker.isStringGreaterOrEquals(this, referenceA, referenceB))
			{
				failer.failStringGreaterOrEquals(this, "referenceA", "referenceB", "Extra info goes here");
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
	public void testComparableEqualsFailNoMessage() {
		String referenceA = "_a.abd";
		String referenceB = "_a.abd";
		try
		{
			if(checker.isStringGreaterOrEquals(this, referenceA, referenceB))
			{
				failer.failStringGreaterOrEquals(this, "referenceA", "referenceB");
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
	public void testComparableEqualsFailMessage() {
		String referenceA = "a.abe";
		String referenceB = "a.abe";
		try
		{
			if(checker.isStringGreaterOrEquals(this, referenceA, referenceB))
			{
				failer.failStringGreaterOrEquals(this, "referenceA", "referenceB", "Extra info goes here");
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
	public void testComparableGreaterOrEqualsNoFail() {
		String referenceA = "a.abb";
		String referenceB = "a.abc";
		if(checker.isStringGreaterOrEquals(this, referenceA, referenceB))
		{
			failer.failStringGreaterOrEquals(this, "referenceA", "referenceB");
		}
		assertTrue("Expected referenceA & referenceB to pass the equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*StringGreaterOrEqualsTest.testComparableEqualsFailNoMessage: String 'referenceA'(_a.abd) is greater than or equal to String 'referenceB'(_a.abd).*

*StringGreaterOrEqualsTest.testComparableGreaterFailMessage: String 'referenceA'(a.abd) is greater than or equal to String 'referenceB'(_a.abd). Extra info goes here.*

*StringGreaterOrEqualsTest.testComparableEqualsFailMessage: String 'referenceA'(a.abe) is greater than or equal to String 'referenceB'(a.abe). Extra info goes here.*

*StringGreaterOrEqualsTest.testComparableGreaterFailNoMessage: String 'referenceA'(a.abe) is greater than or equal to String 'referenceB'(a.abd).*
