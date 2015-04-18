[StringGreaterTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/strings/StringGreaterTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testComparableGreaterFailNoMessage() {
		String referenceA = "a.abe";
		String referenceB = "a.abc";
		try
		{
			if(checker.isStringGreater(this, referenceA, referenceB))
			{
				failer.failStringGreater(this, "referenceA", "referenceB");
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
		String referenceA = "a.abe";
		String referenceB = "a.abc";
		try
		{
			if(checker.isStringGreater(this, referenceA, referenceB))
			{
				failer.failStringGreater(this, "referenceA", "referenceB", "Extra info goes here");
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
	public void testComparableGreaterNoFail() {
		String referenceA = "a.aba";
		String referenceB = "a.abb";
		if(checker.isStringGreater(this, referenceA, referenceB))
		{
			failer.failStringGreater(this, "referenceA", "referenceB");
		}
		assertTrue("Expected referenceA & referenceB to pass the equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*StringGreaterTest.testComparableGreaterFailMessage: String 'referenceA'(a.abe) is greater than String 'referenceB'(a.abc). Extra info goes here.*

*StringGreaterTest.testComparableGreaterFailNoMessage: String 'referenceA'(a.abe) is greater than String 'referenceB'(a.abc).*
